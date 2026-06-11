# Research: sources/bpf-next/arch/mips/include/asm/smp-cps.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/smp-cps.h`
- Purpose: definitions for MIPS CPS (Coherent Processing System) SMP boot/power-management support.
- Important symbols: boot configuration structs `vpe_boot_config`, `core_boot_config`, `cluster_boot_config`; `CPS_ENTRY_PATCH_INSNS`; APIs for core boot/init, VPE boot, PM save/restore, and exception entry symbols.
- Integration: shared contract between CPS SMP implementation, early boot code, and assembly that references cluster/core/VPE boot state.
- Risks/study notes: structure contents are low-level boot data, so races and memory placement matter. Under `!CONFIG_MIPS_CPS`, `mips_cps_smp_in_use()` compiles to `false`, letting common code test availability cheaply.
