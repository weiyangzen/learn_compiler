# Research: sources/bpf-next/drivers/media/usb/gspca/spca505.c

Source group: `group-002260-e200151ae9d9`
Grouped report: `Docs/researches/groups/group-002260-e200151ae9d9_research.md`

## `sources/bpf-next/drivers/media/usb/gspca/spca505.c`
This is a raw SPCA505/SPCA505b driver with subtype split between `IntelPCCameraPro` and `Nxultra`. `struct sd` only stores the subtype. Modes use `V4L2_PIX_FMT_SPCA505` and cover 160x120 through 640x480, with Intel devices omitting 640x480.

The file is organized around two families of table-driven setup: `spca505_*` for the original chip and `spca505b_*` for Nxultra. `write_vector` applies the init/open tables; `sd_init` selects the appropriate init set and `sd_start` selects the open set, verifies a sensor register (`reg_read(0x06, 0x16)`), then programs mode-specific compression/size registers from `mode_tb` and enables the USB ISO engine. `sd_pkt_scan` is simple raw-frame assembly with a 10-byte header skip on start packets.

Integration is standard GSPCA. The only exposed V4L2 control is brightness, implemented with inverted arithmetic in `setbrightness` and written across two registers. `sd_stopN` disables ISO streaming; `sd_stop0` performs a more complete power/reset sequence when the device is still present.

Risks and study notes: nearly all hardware behavior is magic-value driven. Error handling is partial: some writes are ignored, while a few reads are checked. The startup tables suggest copied/duplicated sequences and comments note uncertain meaning for many registers. The mode selection path should be read with `mode_tb` because `priv` values are non-linear.
