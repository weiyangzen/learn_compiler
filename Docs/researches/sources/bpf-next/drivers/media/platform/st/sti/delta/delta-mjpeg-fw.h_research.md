# Research: sources/bpf-next/drivers/media/platform/st/sti/delta/delta-mjpeg-fw.h

Source group: `group-002215-24b8362bbe5f`
Grouped report: `Docs/researches/groups/group-002215-24b8362bbe5f_research.md`

## `sources/bpf-next/drivers/media/platform/st/sti/delta/delta-mjpeg-fw.h`
- Purpose: firmware-facing ABI definition for MJPEG decode commands and return values.
- Important symbols: `jpeg_video_decode_init_params_t`, `jpeg_decode_params_t`, `jpeg_decode_return_params_t`, buffer-address structs, enums for enable flags, decimation factors, additional flags, and detailed firmware error codes.
- Dependencies: pure type/enum header; consumed by codec and IPC paths.
- Integration role: hard contract between Linux driver and remote decoder firmware. Field sizes are all 32-bit oriented to keep message layout stable.
- Risks: any layout mismatch breaks firmware communication; one enum value appears suspiciously malformed (`JPEG_VDEC_ADVANCED_2_INT = 0x000000208`), which is likely intentional legacy ABI but worth verifying against firmware sources.
- Study notes: the driver uses only a small subset here: init params, decode params, return status, error enum, and `JPEG_ADDITIONAL_FLAG_420MB`.
