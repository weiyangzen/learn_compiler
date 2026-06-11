# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_cmd.h

Source group: `group-003320-21a073e288d3`
Grouped report: `Docs/researches/groups/group-003320-21a073e288d3_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/atomisp_cmd.h`

Purpose: public prototype/constant header for the command layer implemented in `atomisp_cmd.c`.

Important symbols/configuration:
- PCI/MSI bit definitions: `MSI_ENABLE_BIT`, `INTR_DISABLE_BIT`, `BUS_MASTER_ENABLE`, `MEMORY_SPACE_ENABLE`, `INTR_IER`, `INTR_IIR`.
- Declares the major control surfaces: reset/power/frequency scaling, IRQ handlers, format negotiation, parameter programming, buffer completion, sensor input selection, raw-buffer lock/unlock, and event injection.
- Exposes helper entry points used across the driver, including `atomisp_get_padding()`, `atomisp_try_fmt()`, `atomisp_set_fmt()`, `atomisp_apply_css_parameters()`, `atomisp_handle_parameter_and_buffer()`, `atomisp_free_css_parameters()`.

Dependencies:
- Pulls in UAPI-ish AtomISP definitions from `../../include/linux/atomisp.h`.
- Depends on V4L2/video core types, `atomisp_internal.h`, and CSS headers `ia_css_types.h` / `ia_css.h`.

Integration role:
- This is the interface contract between the command module and the rest of the driver. It exposes which functions are expected to be callable from file ops, subdev ops, interrupt setup, and CSS integration code.

Risks:
- The header exposes a very broad API surface; tight coupling is high.
- There are declarations without visible implementations in the provided subset, e.g. `atomisp_get_invalid_frame_num()` and `get_atomisp_format_bridge_from_mbus()`, so callers rely on definitions elsewhere.
- One prototype uses `struct atomisp_video_pipe *asd` in `atomisp_flush_params_queue()`; naming is harmless but misleading.

Study notes:
- Use this file as an index into `atomisp_cmd.c`.
- Group the prototypes mentally into: IRQ/recovery, format/input selection, parameter copy/apply, per-feature controls, and raw-buffer utilities.
