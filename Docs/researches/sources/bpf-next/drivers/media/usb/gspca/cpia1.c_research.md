# Research: sources/bpf-next/drivers/media/usb/gspca/cpia1.c

Source group: `group-002255-e4c96053ecee`
Grouped report: `Docs/researches/groups/group-002255-e4c96053ecee_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/cpia1.c`
- Purpose: large GSPCA subdriver for Vision CPiA v1 cameras, implementing device command transport, power-state sequencing, sensor/compression/flicker/exposure management, QX3 microscope extras, and frame parsing.
- Important symbols: dense command namespace (`CPIA_COMMAND_*`), `struct cam_params` for mirrored camera state, and `struct sd` for runtime state including automatic exposure/flicker bookkeeping.
- Transport/config: `cpia_usb_transferCmd()` sends 8-byte command blocks over vendor control transfers; `do_command()` and `do_command_extended()` encode/decode camera protocol responses into `cam_params`.
- Streaming setup: `sd_start()` powers the camera up, validates status/version, derives ROI and CIF/QCIF mode from `curr_mode`, programs compression/color/exposure/flicker/frame-rate settings, then starts continuous capture with `InitStreamCap`.
- Runtime adaptation: `monitor_exposure()` and `restart_flicker()` dynamically adjust sensor FPS, exposure, gain, APCOR, and flicker-control state based on frame header telemetry; this is the most algorithmically rich part of the file.
- Controls/integration: V4L2 controls cover brightness/contrast/saturation, power-line frequency, optional QX3 illuminators, and a custom compression-target menu. `sd_pkt_scan()` validates 64-byte frame headers and tracks camera exposure/FPS from those headers.
- Risks/study notes: protocol/state handling is complex and firmware-version-sensitive, especially for `1.02`. Many constants are copied from vendor documentation or Windows-driver behavior, so regressions are likely if sequencing changes.
