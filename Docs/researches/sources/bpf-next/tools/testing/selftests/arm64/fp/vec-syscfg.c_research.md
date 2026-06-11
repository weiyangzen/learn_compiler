# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/vec-syscfg.c

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/vec-syscfg.c`
- Purpose: tests procfs and `prctl()` interfaces controlling default/current SVE and SME vector lengths, including inheritance and `_ONEXEC`.
- Important symbols/config: `vec_data[]` table for SVE/SME, `proc_read_default`, `proc_write_min/max`, `prctl_set_no_child`, `prctl_set_for_child`, `prctl_set_onexec`, `prctl_set_all_vqs`, `change_sve_with_za`.
- Dependencies: `/proc/sys/abi/*_default_vector_length`, `rdvl-*` helper binaries, `prctl`, HWCAP detection, `kselftest`.
- Integration role: system-configuration level validation rather than raw register-state testing.
- Risks/study notes: root required for procfs writes; `change_sve_with_za()` intentionally only smoke-tests “can still use SME after SVE VL change” and leaves a TODO for actual ZA preservation verification.
