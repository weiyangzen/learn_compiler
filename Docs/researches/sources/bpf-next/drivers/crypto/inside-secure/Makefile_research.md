# Research: sources/bpf-next/drivers/crypto/inside-secure/Makefile

Source group: `group-001236-3c02ba9bd5c1`
Grouped report: `Docs/researches/groups/group-001236-3c02ba9bd5c1_research.md`

## `sources/bpf-next/drivers/crypto/inside-secure/Makefile`
Purpose: top-level build file for Inside Secure drivers in this subtree.

Important symbols/configuration: `crypto_safexcel-objs := safexcel.o safexcel_ring.o safexcel_cipher.o safexcel_hash.o` defines the Safexcel module composition, and `obj-y += eip93/` always descends into the `eip93` subdirectory.

Dependencies: Kbuild only.

Integration role: establishes that EIP93 is a separate nested build target alongside Safexcel, not folded into the same object.

Risks: none in logic here.

Study notes: useful for understanding subtree organization and which object files belong to the parent Safexcel driver versus the EIP93 child directory.
