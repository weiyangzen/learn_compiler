# Research: sources/bpf-next/tools/testing/selftests/arm64/mte/check_ksm_options.c

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/mte/check_ksm_options.c`
- Purpose: checks that tagged MTE pages are not merged by KSM after `MADV_MERGEABLE`.
- Important symbols/config: `PATH_KSM`, cached `ksm_sysfs[]`, `mte_ksm_setup/restore`, `mte_ksm_scan`, `check_madvise_options`.
- Dependencies: KSM sysfs knobs, MTE helper layer, `madvise`, signal handlers.
- Integration role: validates interaction between MTE tags and kernel same-page merging.
- Risks/study notes: requires KSM enabled/configurable and mutates global system knobs; pass condition is inverted relative to ordinary KSM success because tagged pages are expected not to merge.
