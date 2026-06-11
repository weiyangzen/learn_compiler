# Research: sources/bpf-next/drivers/media/usb/gspca/etoms.c

Source group: `group-002256-93593ba3bfa8`
Grouped report: `Docs/researches/groups/group-002256-93593ba3bfa8_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/etoms.c`
- Purpose: GSPCA driver for Etoms ET61x151 webcams with two sensor families: `PAS106` and `TAS5130CXX`.
- Important symbols: `reg_r`, `reg_w_val`, `reg_w` access bridge registers; `i2c_w` / `i2c_r` proxy sensor register access; `Et_init1` and `Et_init2` are separate sensor init flows; `do_autogain` computes luma from `ET_LUMA_CENTER` and adjusts PAS106 gain.
- Dependencies/integration: Uses GSPCA control hooks, `dq_callback` for periodic autogain, V4L2 controls for brightness/contrast/saturation/autogain, and sensor choice from `usb_device_id.driver_info`.
- Risks: USB helpers ignore return codes and do not funnel errors through `usb_err`; many undocumented register writes; autogain only really works for PAS106; packet parsing trusts header layout and uses `data[0..5]` without guarding very short packets.
- Study notes: Resolution tables differ by sensor; `cam_mode[].priv` doubles as low/high-resolution selector for compression/pixel-clock programming.
