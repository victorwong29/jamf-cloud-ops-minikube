# jamf-cloud-ops-minikube
A local Kubernetes lab built with Minikube and Docker to simulate a Jamf-like Cloud Ops environment.

This project was designed to help bridge my background in Jamf technical support with hands-on Cloud Operations skills. It includes multi-tenant customer namespaces, application and database services, ingress routing, operational tooling through a Bash wrapper, and a simple change-control simulation workflow.

**Goal**
Simulate how Jamf Cloud Operations would operate hosted Jamf instances in a cloud native environment using Kubernetes plus an orchestration layer (Atlas/Hermes wrapper).

**Objectives**
-	Build and operate a multi-tenant SaaS app in Kubernetes
-	Perform rolling upgrades
-	Simulate pod incidents
-	Monitor instance health
-	Follow change-control style workflows

**Components**
-	Minikube (single-node cluster)
-	Two mock services
	app (represents Jamf Pro)
	db (represents managed DB)
-	Multiple namespaces
	customer-a
	customer-b
-	Operator wrapper (Hermes analogue)
-	Change control documentation

Tooling: Docker (used as driver), Minikube, Atlas (for hermes)

**Summary of steps performed**
Setting up the local environment.
Created namespaces in Minikube.
Created a yaml file for both app deployments and services and applied it to all namespaces.

Actions performed
- Simulated a “Jamf Pro version upgrade” by editing the image parameter e.g. "nginx: 1.25" then applied it to a namespace.
Confirmed rollout status by running a 'kubectl rollout status' command on the namespace.
- Simulated a pod crash scenario by running a 'kubectl delete pod' command on a namespace.
Discovered that Minikube auto-recoeved after running 'kubectl get pods'

