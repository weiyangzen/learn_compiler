# Research: sources/bpf-next/tools/perf/tests/shell/coresight/asm_pure_loop/Makefile

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/coresight/asm_pure_loop/Makefile`
- Purpose: builds and installs the `asm_pure_loop` test binary.
- Important symbols/config: only builds when `CORESIGHT` is defined and `ARCH` is `arm64`; uses `-nostdlib -static` to preserve exact instruction layout.
- Dependencies/integration: includes a local `Makefile.miniconfig` and perf install variables.
- Risks/study notes: silent no-op on unsupported configs is expected.
