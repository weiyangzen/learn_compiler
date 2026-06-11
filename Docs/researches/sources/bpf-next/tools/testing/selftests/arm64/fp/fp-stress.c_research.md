# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/fp-stress.c

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/fp-stress.c`
- Purpose: stress harness that launches many FP/SVE/SME/ZA/ZT worker binaries and periodically signals them to provoke save/restore and signal-frame activity.
- Important symbols/config: `child_data`, `SIGNAL_INTERVAL_MS`, `startup_pipe` barrier, `probe_vls()`, `start_fpsimd/kernel/sve/ssve/za/zt()`.
- Dependencies: external worker binaries (`fpsimd-test`, `kernel-test`, `sve-test`, `ssve-test`, `za-test`, `zt-test`), `epoll`, `prctl`, HWCAP detection, `kselftest`.
- Integration role: top-level concurrency/stress driver for the whole FP selftest family.
- Risks/study notes: children are identified as “running” once they emit any output, so a silent early failure can skew timing; startup uses inherited VL via `PR_SVE_VL_INHERIT` / `PR_SME_SET_VL`; note likely typo in `start_za()` using `PR_SVE_VL_INHERIT` with SME setter rather than `PR_SME_VL_INHERIT`.
