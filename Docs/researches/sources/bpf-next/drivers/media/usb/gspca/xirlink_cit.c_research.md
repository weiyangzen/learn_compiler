# Research: sources/bpf-next/drivers/media/usb/gspca/xirlink_cit.c

Source group: `group-002263-81a228bc1599`
Grouped report: `Docs/researches/groups/group-002263-81a228bc1599_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/xirlink_cit.c`
- Purpose: GSPCA driver for multiple Xirlink/IBM/Veo C-It camera variants, each with distinct register scripts, mode tables, and control semantics; it also handles a camera button and optional RCA input quirks.
- Important symbols/configuration: `struct sd` tracks model, optional lighting control, button state, SOF parsing state, and whether control writes require stream restart; module params `ibm_netcam_pro` and `rca_input` select alternative init paths; mode tables differ by model (`model0_mode`, `cif_yuv_mode`, `vga_yuv_mode`, `model2_mode`).
- Dependencies: built on GSPCA, V4L2 controls, optional input subsystem support, and raw USB vendor register accesses (`cit_write_reg`, `cit_read_reg`). A large part of the file is made of handwritten register/micro-sequence helpers such as `cit_Packet_Format1()` and model-specific init/start routines.
- Integration role: `sd_config()` chooses the model and exported modes from USB revision info; `sd_init()` performs limited pre-init for some models; `sd_start()` dispatches to `cit_start_model*()` and then arms streaming; `sd_pkt_scan()` uses model-specific SOF signatures from `cit_find_sof()` to split frames; `sd_init_controls()` exposes a different control set per model.
- Risks: most device programming is opaque magic sequencing with very weak abstraction; model handling is sprawling and duplicated, with many comments noting uncertain behavior, Windows-trace-derived values, and untested assumptions; some controls stop and restart the stream (`stop_on_control_change`), which is disruptive and stateful; `cit_write_reg()` logs errors but always returns `0`, so callers do not see write failures directly.
- Study notes: the primary structure is “select model, run matching start script, parse matching SOF pattern”; `cit_get_packet_size()` / `cit_get_clock_div()` show how transport bandwidth influences frame rate; button handling only applies to selected models and is polled through `dq_callback`.
