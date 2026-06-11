# Research: sources/bpf-next/drivers/media/usb/gspca/gspca.h

Source group: `group-002256-93593ba3bfa8`
Grouped report: `Docs/researches/groups/group-002256-93593ba3bfa8_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/gspca.h`
- Purpose: Public internal header for GSPCA subdrivers.
- Important symbols: debug levels, `struct cam` mode/transfer description, `struct sd_desc` callback table, packet type enum, `struct gspca_dev` shared per-device state, and exported framework APIs.
- Dependencies/integration: Included by every subdriver here; couples them to V4L2, videobuf2, USB, and optional input support.
- Risks: `struct sd_desc` has many optional callbacks, so missing initialization changes framework behavior materially; `gspca_dev` is large and shared across core/subdrivers, making field ownership important.
- Study notes: For research, this header defines the subdriver contract more clearly than any single subdriver source.
