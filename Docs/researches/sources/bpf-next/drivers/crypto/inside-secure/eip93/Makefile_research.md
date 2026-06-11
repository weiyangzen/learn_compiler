# Research: sources/bpf-next/drivers/crypto/inside-secure/eip93/Makefile

Source group: `group-001236-3c02ba9bd5c1`
Grouped report: `Docs/researches/groups/group-001236-3c02ba9bd5c1_research.md`

## `sources/bpf-next/drivers/crypto/inside-secure/eip93/Makefile`
Purpose: build glue for the EIP93 driver.

Important symbols/configuration: `obj-$(CONFIG_CRYPTO_DEV_EIP93) += crypto-hw-eip93.o`, with component list `eip93-main.o eip93-common.o eip93-cipher.o eip93-aead.o eip93-hash.o`.

Dependencies: Kbuild only.

Integration role: shows the EIP93 driver is split into control/common, cipher, AEAD, and hash implementation units, which matches the Kconfig help text.

Risks: none in logic here.

Study notes: useful for file discovery only; there are no tests or auxiliary build targets visible in this subset.
