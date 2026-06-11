# Research: sources/bpf-next/drivers/ata/sata_gemini.h

Source group: `group-001049-c6fad1bb4b6d`
Grouped report: `Docs/researches/groups/group-001049-c6fad1bb4b6d_research.md`

## `sources/bpf-next/drivers/ata/sata_gemini.h`
- Purpose: small public header defining the Gemini bridge interface shared with other ATA code.
- Key symbols/config: opaque `struct sata_gemini`, `enum gemini_muxmode`, and exported helpers to acquire the singleton, check whether a given ATA controller is bridged, query mux mode, and start/stop a bridge.
- Dependencies/integration: this header is the cross-file API contract for Gemini bridge consumers; implementation lives in `sata_gemini.c`.
- Risks/study notes: API is intentionally minimal and stateful; consumers must handle `ERR_PTR(-EPROBE_DEFER)` from `gemini_sata_bridge_get()` and the possibility that a controller is not bridged in mux modes 2 or 3.
