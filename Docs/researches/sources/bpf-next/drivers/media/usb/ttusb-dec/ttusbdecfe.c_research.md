# Research: sources/bpf-next/drivers/media/usb/ttusb-dec/ttusbdecfe.c

Source group: `group-002268-cdcea3e6eaa5`
Grouped report: `Docs/researches/groups/group-002268-cdcea3e6eaa5_research.md`

## `sources/bpf-next/drivers/media/usb/ttusb-dec/ttusbdecfe.c`
- Purpose: frontend shim presenting DEC device tuning/status functionality through standard DVB frontend ops for DVB-T and DVB-S models.
- Important symbols: `struct ttusbdecfe_state`, LOF constants `LOF_HI` / `LOF_LO`, command-backed tuning/status handlers (`ttusbdecfe_dvbt_set_frontend`, `ttusbdecfe_dvbt_read_status`, `ttusbdecfe_dvbs_set_frontend`, `ttusbdecfe_dvbs_diseqc_send_master_cmd`, voltage/tone setters), and exported attach helpers.
- Integration role: wraps the transport driver’s `send_command` callback from `ttusbdecfe_config` so the higher-level `ttusb_dec.c` driver can register a frontend without a dedicated demod driver.
- Dependencies: DVB frontend core and the command transport supplied by `ttusb_dec.c`.
- Risks: DVB-S `read_status()` always reports full lock, so lock quality/status is synthetic rather than measured. DVB-T tuning only programs frequency in the visible command payload and ignores bandwidth/constellation/FEC details from `dtv_property_cache`.
- Study notes: the frontend is effectively a protocol adapter, not a hardware demod implementation; most real work is delegated to opaque device firmware commands `0x71`/`0x72`/`0x73`.
