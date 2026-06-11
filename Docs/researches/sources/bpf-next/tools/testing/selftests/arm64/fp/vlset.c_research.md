# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/vlset.c

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/vlset.c`
- Purpose: CLI utility that sets SVE or SME vector-length state for a command using `prctl(...SET_VL_ONEXEC...)` then `execvp()`.
- Important symbols/config: options `--force`, `--inherit`, `--no-inherit`, `--max`, `--sme`; `set_ctl/get_ctl` switch between SVE and SME.
- Dependencies: HWCAP_SVE check, `prctl`, `execvp`, sigcontext VL masks/constants.
- Integration role: helper tool for manual or scripted testing of vector-length inheritance behavior.
- Risks/study notes: HWCAP presence check only covers SVE even in `--sme` mode; flags validation uses bit-mask logic that is terse and worth rereading before modification.
