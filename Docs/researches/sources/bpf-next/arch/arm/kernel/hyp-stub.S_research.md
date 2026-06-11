# Research: sources/bpf-next/arch/arm/kernel/hyp-stub.S

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/hyp-stub.S`
- Purpose: installs a minimal EL2/HYP stub on ARMv7 virtualization-capable systems so the kernel can later use HVC-based services and stable vector handling.
- Important symbols/config: `__boot_cpu_mode`, `__hyp_stub_install`, `__hyp_stub_install_secondary`, `__hyp_stub_do_trap`, `__hyp_set_vectors`, `__hyp_soft_restart`, `__hyp_stub_vectors`; `ZIMAGE`, `CONFIG_ARM_ARCH_TIMER`, `CONFIG_ARM_GIC_V3`.
- Dependencies: boot code in `head.S`, HYP CP15 registers (`HVBAR`, `HCR`, `HSCTLR`, `HDCR`, timer/GIC sysregs), boot-mode macros from `asm/virt.h`.
- Integration role: records primary CPU boot mode, verifies secondaries match, programs HYP vectors/traps, exposes tiny HVC ABI for vector replacement and soft restart.
- Risks: must run with MMU/D-cache off and is intentionally non-ABI; mixed boot modes cause global disablement via `BOOT_CPU_MODE_MISMATCH`; firmware may force off GIC SRE or limit timer access.
- Study notes: the code preserves primary boot mode in `.data` rather than `.bss` so early boot zeroing does not erase it.
