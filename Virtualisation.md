# Virtualisation Notes

## What is virtualisation?
=> Its the concept of multiple machines sharing the same physical server.

## Why do we need virtualisation?
=> cause it's cost efficient and scalable

## How does it happen?
=> The physical server is divided into multiple Virtual machines, through what's called a "Hypervisor". Each vm has it's own CPU, RAM and storage and it acts independant eventhough they all share the same physical server.

---

## Virtualisations components:

### I - Hypervisor
It's the core technology behind virtualisation. It's the software that creates and manages VM's

- it divides a computer into multiple virtual ones
- it gives each one its own share of CPU, RAM and storage
- controls the lifecycle of vm's (start, stop, refresh, delete, pause, clone ....)

**There are two types of Hypervisors:**

**Type 1:** it runs directly on the physical hardware, making it fast, reliable and good for professional environments.

**Type 2:** it runs within an existing OS (its usually an app like Oracle Virtual box for example). It's easier to install, and good for learning and testing

---

### II - Virtual Machines
It's a virtual computer created by the Hypervisor, eventhough it's virtual it acts as a real machine.

- it has its own cpu, ram and storage
- it's isolated, meaning if one VM breaks, the others keep working fine
- it can run any operating system

**2 use cases of VM's:**

- You want to run a different OS like kali, but you don't want to buy a whole other System so you just install a hypervisor and run Kali on it.
- You want to test a suspicious software, you do that in a VM to stay safe and protect your main computer from infection.