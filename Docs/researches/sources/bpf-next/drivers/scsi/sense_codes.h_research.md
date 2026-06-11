# Research: sources/bpf-next/drivers/scsi/sense_codes.h

Source group: `group-003277-a8fac4fe922f`
Grouped report: `Docs/researches/groups/group-003277-a8fac4fe922f_research.md`

## `sources/bpf-next/drivers/scsi/sense_codes.h`
Purpose: canonical table of SCSI Additional Sense Code / Additional Sense Code Qualifier pairs mapped to human-readable strings.

Important symbols/configuration:
- Repeated `SENSE_CODE(0xNNNN, "...")` macro invocations; actual consumer macro definition is external.
- Covers broad ASC/ASCQ space including media, power, zoning, protection, encryption, resource, and enclosure-related conditions.
- Header comment cites T10 ASC list provenance.

Dependencies:
- Pure macro-data header; depends entirely on includer defining `SENSE_CODE`.

Integration role:
- Intended as a generated-like shared source of textual sense descriptions for error decoding elsewhere in the SCSI subsystem.

Risks:
- This is effectively a lookup-table ABI for diagnostics/logging; edits affect user-visible error strings.
- It is data-only and unsorted code-generation assumptions would matter to includers, but none are visible here.

Study notes:
- Zoned-specific codes visible here include examples like `0x2109` (“Attempt to access gap zone”), `0x2A16` (“Zone reset write pointer recommended”), `0x2C0D` (“Reset write pointer not allowed”), `0x3F17` (“Zone transition to full”), and resource exhaustion variants.
