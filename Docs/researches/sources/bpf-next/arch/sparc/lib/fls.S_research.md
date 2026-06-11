# Research: sources/bpf-next/arch/sparc/lib/fls.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/fls.S`
Default `fls` implementation, explicitly documented as boot-time patchable on T4+. It checks progressively larger high-bit masks (`0xffff0000`, `0xff000000`, `0xf0000000`, `0xc0000000`) to compute the 1-based highest-set-bit position for 32-bit inputs. Integration is the baseline until `NG4fls`-style patching takes over.
