# Research: sources/bpf-next/drivers/net/wwan/Makefile

Source group: `group-002920-d1d2cc71e9db`
Grouped report: `Docs/researches/groups/group-002920-d1d2cc71e9db_research.md`

## `sources/bpf-next/drivers/net/wwan/Makefile`
- Purpose: top-level build map for WWAN drivers.
- Important symbols: `obj-$(CONFIG_WWAN) += wwan.o`, plus per-driver module entries for hwsim, MHI, Qualcomm, RPMSG, IOSM, and T7xx.
- Dependencies/integration: ties Kconfig symbols to built objects and subdirectories.
- Risks: none in logic; correctness is purely symbol-to-object mapping.
- Study notes: the WWAN core is `wwan.o` built from `wwan_core.o`, while larger drivers like IOSM and T7xx live in subdirectories.
