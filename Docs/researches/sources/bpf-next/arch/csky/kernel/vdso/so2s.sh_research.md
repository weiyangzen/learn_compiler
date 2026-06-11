# Research: sources/bpf-next/arch/csky/kernel/vdso/so2s.sh

Source group: `group-000745-e2a23f0cd4d4`
Grouped report: `Docs/researches/groups/group-000745-e2a23f0cd4d4_research.md`

## `sources/bpf-next/arch/csky/kernel/vdso/so2s.sh`
Transforms `nm -D` output from the built vDSO into assembly `.global`/`.set` symbol definitions. The script hardcodes the `@@LINUX_5.10` version suffix pattern, so study note: version-script changes would require keeping this filter in sync.
