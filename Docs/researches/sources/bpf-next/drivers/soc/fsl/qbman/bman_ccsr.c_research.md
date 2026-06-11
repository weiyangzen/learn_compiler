# Research: sources/bpf-next/drivers/soc/fsl/qbman/bman_ccsr.c

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/fsl/qbman/bman_ccsr.c`
- Purpose: global BMan CCSR driver for hardware discovery, FBPR private-memory setup, error IRQ handling, and BPID allocator pool creation.
- Important symbols: `bman_ip_rev` export; `bm_set_memory()` programs or validates FBPR base/size; `qbman_init_private_mem()` is used to obtain reserved memory; `fsl_bman_probe()` reads hardware revision, configures FBPR, requests the error IRQ, enables interrupts, and seeds `bm_bpalloc`.
- Dependencies/integration: platform driver bound to `fsl,bman`; shares globals with portal/runtime code; reserved-memory behavior comes from `dpaa_sys.c`.
- Risks: FBPR base cannot be changed once programmed, so kexec/reprobe handling uses `__bman_requires_cleanup`; error IRQ enablement is broad (`0xffffffff`) except BSCN masking; behavior depends on exact IP revision matching.
- Study notes: `bman_is_probed()` returns `-1/0/1` style state, which the portal probe uses for deferral/failure logic.
