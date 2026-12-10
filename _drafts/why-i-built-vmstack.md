---
title: "Why I built VMStack"
description: "As a cybersecurity instructor I needed every student to have their own lab VM — without giving them Proxmox access. Here's why I built VMStack, and why it's free for small labs."
---

<!-- DRAFT — Yves: rewrite the parts in [brackets] in your own words. Keep it personal: that is what makes it work. -->

I teach cybersecurity at Syntra: pentesting, Active Directory, security engineering. Every one of those courses needs the same thing: **every student needs their own machines to break and fix.**

## The problem

[Describe how it went before VMStack. For example: creating VMs by hand before every class, students sharing VMs, giving students Proxmox access and hoping nothing breaks, cleaning up afterwards. How much time did it cost you per course?]

Cloud labs exist, but they come with cloud accounts, cloud bills and student data on someone else's servers. Most schools already have a Proxmox server. What was missing was a simple, safe way to let students use it themselves.

## What I built

VMStack is a small portal that runs next to Proxmox:

1. **Students register** with their email address.
2. **A teacher approves** them — nobody gets in without approval.
3. **Students launch their own VM** from a template, Ubuntu or Windows 11, cloned and set up with cloud-init.

No Proxmox accounts for students. No tickets for the IT team.

## Tested in a real classroom

[How do your own students use it? How many students, which courses, what changed for you and for them? One concrete detail is worth more than ten adjectives.]

## Free for small labs

VMStack is **free for a single Proxmox node and up to 3 users**, including MFA — because security basics shouldn't be a paid extra. Schools that need multiple nodes, more users and audit logging can buy a Pro license.

## Try it

Installation takes about five minutes: see the [quick start on GitHub](https://github.com/vmstack-io/vmstack#readme). Questions or ideas? Join the [community on GitHub Discussions](https://github.com/vmstack-io/vmstack/discussions) or mail [hello@vmstack.io](mailto:hello@vmstack.io).

— Yves
