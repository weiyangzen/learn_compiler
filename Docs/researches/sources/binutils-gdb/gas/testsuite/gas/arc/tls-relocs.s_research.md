# Research: sources/binutils-gdb/gas/testsuite/gas/arc/tls-relocs.s

Source group: `group-000219-9997de8de9c7`
Grouped report: `Docs/researches/groups/group-000219-9997de8de9c7_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/arc/tls-relocs.s`
Purpose: ARC TLS relocation syntax coverage. Important symbols/config: `.cpu HS`, `@tlsie`, `@tlsgd`, `@dtpoff`, `@tpoff`, and `.tls_gd_ld @.tdata\`bl @func@plt`. Dependencies: ARC TLS relocation emitters and special `.tls_gd_ld` pseudo-op. Integration role: linker/ABI-facing TLS regression. Risks/study: last line is the most specialized syntax and likely the main bug surface.
