# Research: sources/bpf-next/arch/xtensa/platforms/iss/include/platform/simcall.h

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/platforms/iss/include/platform/simcall.h`
- Purpose: common high-level ISS/GDBIO simulator-call wrapper API.
- Key symbols/config: exposes `simc_exit/open/close/ioctl/read/write/poll/lseek/argc/argv_size/argv`, conditionally warning when a backend does not implement a given call.
- Dependencies/integration: console, network, and platform setup code call only this wrapper layer, not backend-specific headers.
- Risks/study notes: behavior depends materially on which backend header was included. Some helpers return fallback `-1`/`0` after `WARN_ONCE`, so missing backend support can degrade at runtime rather than build time.
