# Research: sources/binutils-gdb/gas/testsuite/gas/riscv/csr.s

Source group: `group-000263-2d9d01a35b3f`
Grouped report: `Docs/researches/groups/group-000263-2d9d01a35b3f_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/riscv/csr.s`
Purpose: broad positive catalog of accepted CSR names across privileged-spec revisions, extensions, aliases, and some dropped names. Important configuration is the `csr` macro, which expands each name into both `csrr` and `csrw`, so the file validates read and write spellings uniformly. Dependencies are CSR name databases, extension/version gating, and alias handling; study note: comments record spec provenance, making this a high-value checklist for name-table maintenance. Risk is that any CSR rename/add/drop must be reflected here or regressions will slip into assembler acceptance.
