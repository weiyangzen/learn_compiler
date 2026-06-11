# Research: sources/bpf-next/drivers/media/pci/bt8xx/dst.c

Source group: `group-002156-b921ea705144`
Grouped report: `Docs/researches/groups/group-002156-b921ea705144_research.md`

## `sources/bpf-next/drivers/media/pci/bt8xx/dst.c`
- Purpose: DVB frontend/card driver for TwinHan DST satellite/terrestrial/cable/ATSC hardware attached through the bt878 bridge.
- Important symbols/config: module params `verbose`, `dst_addons`, `dst_algo`; state machine helpers `dst_comm_init`, `write_dst`, `read_dst`, `dst_command`; capability/type tables `tuner_list[]` and `dst_tlist[]`; frontend ops tables for DVB-S/T/C/ATSC.
- Dependencies: DVB frontend core, bt878 GPIO control API (`bt878_device_control`), I2C transport, `dst_common.h` types/flags, and optional CA attachment.
- Integration role: probes the card microcontroller protocol, identifies firmware/device type, configures TS packet size, exposes `dvb_frontend_ops`, and translates frontend properties into 8/10-byte command packets (`tx_tuna`).
- Risks: protocol handling is largely opaque and table-driven; checksum, ACK, and readiness sequencing must be exact. There is substantial firmware/version branching, magic constants in packet bytes, and limited validation of returned buffers. Error recovery repeatedly toggles GPIO/PIO/reset lines and can mask root causes.
- Study notes: read in this order: low-level GPIO/PIO helpers, `dst_get_device_id`/type tables, `dst_command`, then tuning helpers like `dst_set_freq`, `dst_set_symbolrate`, and `dst_write_tuna`. `dst_type_flags` are the behavioral switchboard.
