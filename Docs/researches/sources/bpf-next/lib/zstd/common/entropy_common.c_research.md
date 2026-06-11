# Research: sources/bpf-next/lib/zstd/common/entropy_common.c

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zstd/common/entropy_common.c`
- Shared FSE/HUF support: version/error wrappers, FSE normalized-count decoding, HUF stats decoding, and optional BMI2-specialized entry points.
- Key symbols are `FSE_readNCount_body()`, `FSE_readNCount_bmi2()`, `HUF_readStats_body()`, and `HUF_readStats_wksp()`; dependencies include `mem.h`, `error_private.h`, `fse.h`, `huf.h`, and `bits.h`.
- Risks/study points: these parsers are compact and branch-heavy, with many corruption checks and bitstream edge cases; the fallback `hbSize < 8` path and BMI2 dispatch are worth tracing carefully.
