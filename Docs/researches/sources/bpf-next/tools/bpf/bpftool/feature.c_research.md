# Research: sources/bpf-next/tools/bpf/bpftool/feature.c

Source group: `group-004415-670c3ad71113`
Grouped report: `Docs/researches/groups/group-004415-670c3ad71113_research.md`

## `sources/bpf-next/tools/bpf/bpftool/feature.c`
- Purpose: implements `bpftool feature` probing and builtin-name listing.
- Important symbols/functions: `probe_*` helpers test syscall presence, kernel config options, program/map type support, helper availability, and ISA/verifier features (`bounded loops`, `v2/v3/v4` ISA extensions, large instruction limits). `section_*()` groups output into JSON/plain/macro modes.
- Dependencies: libbpf probing APIs, optional libcap for privilege dropping/unprivileged mode, procfs/sysfs reads, network device indices for offload probing, and shared bpftool helpers.
- Integration role: discovery/compatibility surface for users and build/test scripts needing structured capability information.
- Risks/study notes: probes intentionally execute small BPF loads and can depend on privileges, verifier behavior, or offload driver quirks; macro output mode suppresses some runtime-only probes; helper support detection sometimes infers capability from verifier log text, which is inherently string-fragile.
