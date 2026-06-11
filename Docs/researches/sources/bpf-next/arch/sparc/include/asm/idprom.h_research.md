# Research: sources/bpf-next/arch/sparc/include/asm/idprom.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/idprom.h`
- Purpose: defines the SPARC IDPROM layout and init entrypoint.
- Key symbols/config: `struct idprom` contains format, machine type, MAC address, manufacture date, 24-bit serial, checksum, and reserved bytes; exported globals are `idprom` and `idprom_init()`.
- Dependencies/integration: includes `linux/types.h`; consumed by platform-identification code such as machine-type decoding.
- Risks/study notes: `id_sernum:24` is a bitfield, so layout/endian assumptions matter if code copies raw PROM bytes directly into the struct.
