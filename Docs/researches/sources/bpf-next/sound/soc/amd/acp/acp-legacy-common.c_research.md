# Research: sources/bpf-next/sound/soc/amd/acp/acp-legacy-common.c

Source group: `group-004262-cbd41ee04f0f`
Grouped report: `Docs/researches/groups/group-004262-cbd41ee04f0f_research.md`

## `sources/bpf-next/sound/soc/amd/acp/acp-legacy-common.c`
Purpose: common hardware/interrupt/power/config logic for modular AMD ACP legacy-style platforms.

- Important symbols: exported resource descriptors (`rn_rsrc`, `rmb_rsrc`, `acp63_rsrc`, `acp70_rsrc`), IRQ path `acp_irq_handler()`, interrupt helpers `acp_enable_interrupts()/acp_disable_interrupts()`, restore helpers for PDM/I2S state, power/reset routines `acp_init()/acp_deinit()`, machine selection `acp_machine_select()`, and config detection `check_acp_config()`.
- Dependencies: `amd.h`, ACPI/PCI/DMI, `mach-config.h`, and structures like `acp_chip_info`, `acp_stream`, `snd_acp_hw_ops` defined outside this manifest.
- Integration role: provides reusable exported logic used by generation-specific ACP drivers: initialize/reset hardware, pick machine devices, restore stream programming after resume, and determine whether PDM/I2S blocks are present from pin config/ACPI state.
- Risks: several exported globals (`acp31_common_hw_ops`, etc.) are mutable copies of the same template; config detection mixes register inspection with ACPI child-property probing and `_WOV` evaluation; suspend/resume restore depends on earlier stream state remaining valid.
- Study notes: conceptually this is the policy/runtime hub for the newer ACP path; per-generation files likely bind these helpers into PCI drivers.
