# Research: sources/bpf-next/arch/x86/include/asm/mce.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/mce.h`
- Purpose: central x86 Machine Check Exception definitions: register bits, log formats, notifier priorities, AMD SMCA metadata, and public MCE hooks.
- Key symbols/config: `MCG_*`, `MCI_STATUS_*`, `MCACOD_*`, `struct mce_log_buffer`, `struct mce_hw_err`, `MAX_NR_BANKS`, `machine_check_poll()`, `do_machine_check()`, many `CONFIG_X86_MCE*` and vendor-gated helpers.
- Dependencies/integration: ties UAPI `asm/mce.h` to kernel logging, notifier chains, per-CPU counters, APEI, Intel CMCI, AMD SMCA decoding, and `copy_mc_fragile`.
- Risks: hardware register bit definitions are correctness-critical; vendor-specific layout in `mce_hw_err.vendor.amd` is documented as externally consumed by decoders, so offset stability matters.
- Study notes: split mentally into three parts: register encodings, error record/log structures, then platform hooks/vendor helpers. The comments around corrected vs uncorrected semantics are useful.
