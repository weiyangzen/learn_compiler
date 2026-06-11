# Research: sources/bpf-next/include/drm/intel/intel_pcode_regs.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/drm/intel/intel_pcode_regs.h`
Extensive PCODE mailbox constant header defining mailbox register layout, error/status codes, many command IDs/subcommands, and helper field-prep macros for CDCLK, SAGV, power, TCCOLD, and related flows. It depends on `_MMIO` plus `REG_*` helpers and integrates into firmware mailbox transactions across many Intel generations; the main risk is that command meaning and error-code interpretation are generation-dependent, so these constants are only safe when paired with correct platform logic.
