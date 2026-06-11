# Research: sources/bpf-next/include/uapi/asm-generic/types.h

Source group: `group-003861-d2fcad428693`
Grouped report: `Docs/researches/groups/group-003861-d2fcad428693_research.md`

## `sources/bpf-next/include/uapi/asm-generic/types.h`
Purpose: generic UAPI integer model selector.

- Important symbols/config: pulls in `asm-generic/int-ll64.h`; comment states the kernel uses the int-ll64 model everywhere here.
- Dependencies: `asm-generic/int-ll64.h`.
- Integration role: centralizes baseline fixed-width integer typedef exposure for arch UAPI headers.
- Risks: tiny file, but extremely foundational; any divergence in included type model would cascade across all UAPI structs.
- Study notes: this is a policy include, not a type-definition site itself.
