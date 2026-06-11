# Research: sources/bpf-next/sound/soc/intel/avs/lnl.c

Source group: `group-004358-f4154d1bdc42`
Grouped report: `Docs/researches/groups/group-004358-f4154d1bdc42_research.md`

## `sources/bpf-next/sound/soc/intel/avs/lnl.c`
Purpose: Lunar Lake style override for core unstall behavior. Key logic is `avs_lnl_core_stall()`, which delegates to `avs_mtl_core_stall()` and, on unstall, enables link-originated interrupt forwarding to DSP firmware by setting `AZX_ML_LCTL_OFLEN` on every HDaudio link. Dependencies are MTL-family core stall code elsewhere and HD-audio link register definitions. Integration role: tiny platform-specific delta layered onto newer ACE/alternative-HDA platforms. Risks/study notes: only the unstall path modifies link interrupt routing; diagnosing missing link-originated firmware interrupts on LNL/FCL-class hardware starts here.
