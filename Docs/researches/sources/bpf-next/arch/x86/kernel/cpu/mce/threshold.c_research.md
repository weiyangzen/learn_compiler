# Research: sources/bpf-next/arch/x86/kernel/cpu/mce/threshold.c

Source group: `group-000925-303a7acfca65`
Grouped report: `Docs/researches/groups/group-000925-303a7acfca65_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/mce/threshold.c`
- Purpose: common threshold-interrupt and corrected-error storm tracking support shared by Intel CMCI and AMD thresholding.
- Important symbols: `mce_save_apei_thr_limit()`, `mce_get_apei_thr_limit()`, `mce_threshold_vector`, `sysvec_threshold`, per-CPU `storm_desc`, `mce_track_storm()`, `cmci_storm_begin()`, `cmci_storm_end()`, `mce_inherit_storm()`.
- Dependencies/config: uses APIC threshold vector, per-CPU storm bookkeeping, and vendor storm callbacks `mce_intel_handle_storm()` / `mce_amd_handle_storm()`.
- Integration role: centralizes “storm” detection policy so vendor backends only need to alter thresholds or interrupt state; also carries the APEI-derived corrected-error threshold into AMD threshold setup.
- Risks/study notes: storm history is a shifting bitmask keyed to time since last observation; AMD threshold mode treats polling-bit clearing differently from Intel (`cmci_storm_end()` skips clearing `mce_poll_banks` when `amd_threshold` is active).
