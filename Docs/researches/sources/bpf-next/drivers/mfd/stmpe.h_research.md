# Research: sources/bpf-next/drivers/mfd/stmpe.h

Source group: `group-002295-3c82317d6a9a`
Grouped report: `Docs/researches/groups/group-002295-3c82317d6a9a_research.md`

## `sources/bpf-next/drivers/mfd/stmpe.h`
**Purpose:** private STMPE core header with transport/variant structs and register/IRQ constants for all supported chips. **Key symbols:** `struct stmpe_variant_info`, `struct stmpe_variant_block`, `struct stmpe_client_info`, many `STMPE*` register definitions, exported core probe/remove prototypes. **Dependencies/integration:** consumed by `stmpe.c` and transport shims; complements the public `<linux/mfd/stmpe.h>`. **Risks/study notes:** many families share layouts only partially, so the indexed-register scheme in the core relies on these constants being exact; this header is essential for mapping variant behavior in `stmpe.c`.
