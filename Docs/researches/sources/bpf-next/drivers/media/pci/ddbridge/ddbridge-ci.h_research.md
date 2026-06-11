# Research: sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-ci.h

Source group: `group-002163-4840cc842886`
Grouped report: `Docs/researches/groups/group-002163-4840cc842886_research.md`

## `sources/bpf-next/drivers/media/pci/ddbridge/ddbridge-ci.h`
Purpose: small public header declaring ddbridge CI attach/detach entry points.

Important symbols/configuration: `ddb_ci_attach(struct ddb_port *port, u32 bitrate)` and `ddb_ci_detach(struct ddb_port *port)`.

Dependencies: `ddbridge.h` for `struct ddb_port`.

Integration role: exposes the CI subsystem to the rest of the ddbridge driver.

Risks: none visible in this header.

Study notes: all behavior is in `ddbridge-ci.c`; this header is only the linkage surface.
