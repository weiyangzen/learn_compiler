# Research: sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/Kconfig

Source group: `group-003075-0a0b19d9d664`
Grouped report: `Docs/researches/groups/group-003075-0a0b19d9d664_research.md`

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/Kconfig`
- Purpose: Config entry for the MMAL-over-VCHIQ service layer.
- Key symbols/config: `BCM2835_VCHIQ_MMAL` depends on `BCM2835_VCHIQ`.
- Integration role: enables the V4L2/MMAL bridge module built in the subdirectory.
- Study notes: help text frames this as the users of “majority of the multimedia services on VideoCore,” so it is a protocol/service layer, not the transport itself.
