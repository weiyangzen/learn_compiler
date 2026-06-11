# Research: sources/bpf-next/arch/x86/crypto/Makefile

Source group: `group-000902-6c4431f823ac`
Grouped report: `Docs/researches/groups/group-000902-6c4431f823ac_research.md`

## `sources/bpf-next/arch/x86/crypto/Makefile`
Purpose: Kbuild mapping from x86 crypto config symbols to object archives and object member lists.

Important symbols/configuration: per-algorithm `obj-$(CONFIG_...)` rules and composite object member lists such as `aesni-intel-y := aesni-intel_asm.o aesni-intel_glue.o`, with 64-bit extras including `aes-ctr-avx-x86_64.o` and `aes-gcm-aesni-x86_64.o`.

Dependencies: Kconfig symbols from the adjacent `Kconfig`.

Integration role: ties configuration to concrete implementation units, especially mixed C/assembly backends.

Risks: none in runtime logic; build linkage is the main concern. Composite object composition is ABI-relevant for symbol provenance and init/exit registration.

Study notes: use this file to locate which assembly files augment which top-level crypto module.
