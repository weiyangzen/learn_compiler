# Research: sources/bpf-next/arch/x86/kernel/cpu/mce/intel.c

Source group: `group-000925-303a7acfca65`
Grouped report: `Docs/researches/groups/group-000925-303a7acfca65_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/mce/intel.c`
- Purpose: Intel/Zhaoxin MCE backend for CMCI ownership/discovery, LMCE enablement, storm threshold control, IMC extra logging, Intel-specific filtering, and usable-address checks.
- Important symbols: `intel_init_cmci()`, `cmci_discover()`, `cmci_clear()`, `cmci_rediscover()`, `intel_init_lmce()`, `mce_intel_feature_init()`, `intel_filter_mce()`, `intel_mce_usable_address()`, and CMCI threshold globals.
- Dependencies/config: depends on `mca_cfg` policy bits (`cmci_disabled`, `ignore_ce`, `bios_cmci_threshold`, `lmce_disabled`), local APIC LVTCMCI, `mce_poll_banks`, `mce_banks_ce_disabled`, storm helpers, and FEAT_CTL LMCE enablement from earlier CPU init.
- Integration role: generic MCE core calls into this file for vendor-specific setup/teardown and corrected-error interrupt handling; threshold storm logic cooperates with `threshold.c`.
- Risks/study notes: CMCI bank ownership is dynamic and coordinated through `MSR_IA32_MCx_CTL2`; storm handling raises thresholds instead of disabling CMCI to preserve prompt handling of uncorrected errors that share a bank; LMCE enablement assumes FEAT_CTL was already locked and programmed.
