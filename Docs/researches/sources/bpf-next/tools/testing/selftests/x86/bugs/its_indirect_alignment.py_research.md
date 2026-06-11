# Research: sources/bpf-next/tools/testing/selftests/x86/bugs/its_indirect_alignment.py

Source group: `group-004675-c6e90f8a8779`
Grouped report: `Docs/researches/groups/group-004675-c6e90f8a8779_research.md`

## `sources/bpf-next/tools/testing/selftests/x86/bugs/its_indirect_alignment.py`
- Purpose: verifies indirect branch patch sites for the ITS mitigation by comparing `.retpoline_sites` in `vmlinux` against live instructions in `/proc/kcore`.
- Important symbols/config: bug key `indirect_target_selection`; skips if aligned thunks are not enabled or retpolines already cover Spectre v2; uses `__retpoline_sites` and `__x86_indirect_its_thunk_r15` runtime symbols.
- Dependencies: `drgn`, `pyelftools`, `capstone`, debug `vmlinux` under `/usr/lib/debug/lib/modules/$(uname -r)/vmlinux`.
- Integration role: moves beyond sysfs strings to inspect whether each recorded retpoline site ends at a “safe” address boundary or targets a suitable ITS thunk/dynamic thunk.
- Risks: script references `capstone.CS_OP_IMM` without importing `capstone` module directly; optional `os.system('cp ...')` is shell-injection-prone for arbitrary paths; safety test `insn_end & 0x20` is heuristic and instruction-class-specific handling is incomplete (`TODO` for `Jcc.32`).
- Study notes: counts pass/fail/unknown per site, not just global pass/fail; the distinction between `vmlinux_site` and live `kcore` site is key.
