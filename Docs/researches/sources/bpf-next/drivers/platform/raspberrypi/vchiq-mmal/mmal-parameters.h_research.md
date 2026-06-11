# Research: sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/mmal-parameters.h

Source group: `group-003076-9c36fd77d95d`
Grouped report: `Docs/researches/groups/group-003076-9c36fd77d95d_research.md`

## `sources/bpf-next/drivers/platform/raspberrypi/vchiq-mmal/mmal-parameters.h`
- Purpose: numeric parameter namespace and payload definitions for MMAL port/component configuration, especially camera/video controls.
- Important symbols: parameter group bases (`MMAL_PARAMETER_GROUP_*`), large enums for common/camera/video parameter IDs, and payload structs such as `mmal_parameter_camera_config`, `mmal_parameter_displayregion`, `mmal_parameter_imagefx_parameters`, and `mmal_parameter_camera_info`.
- Dependencies: relies on `<linux/math.h>` for `struct s32_fract`; these structs are intended to be copied into MMAL parameter message payloads from `mmal-vchiq.c`.
- Integration role: provides the stable IDs and value layouts used by `vchiq_mmal_port_parameter_set()` / `_get()` callers when talking to firmware.
- Risks/study notes: this file is mostly ABI definition, so enum values and struct field order matter more than local logic; several comments mention “Unused?” or implied firmware contracts, which is a sign to verify usage sites before changing anything.
- Extra note: some enums include explicit large sentinel values (`0x7FFFFFFF`) to pin representation expectations across firmware/user boundaries.
