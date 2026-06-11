# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dmub/dmub_srv.h

Source group: `group-001447-a92df736cd7c`
Grouped report: `Docs/researches/groups/group-001447-a92df736cd7c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dmub/dmub_srv.h`
- Purpose: main public interface for the DMUB/DMCUB service layer, covering firmware memory layout, hardware init, command transport, notifications, diagnostics, and power-state tracking.
- Important symbols: status/ASIC/window/notification enums; region and framebuffer structs; `dmub_srv_base_funcs` and `dmub_srv_hw_funcs` vtables; `dmub_srv_create_params`; the large `struct dmub_srv`; and the command/wait/query APIs such as `dmub_srv_hw_init()`, `dmub_srv_fb_cmd_queue()`, `dmub_srv_wait_for_idle()`, and GPINT helpers.
- Integration role: separate from SSPL scaler math, this is the display microcontroller control surface that higher display code uses for firmware-backed operations.
- Dependencies and risks: depends on `inc/dmub_cmd.h` and `dc/dc_types.h`. The header explicitly states the interface is not thread-safe; many public structs expose internal state and large function-pointer tables, so ABI drift or partial initialization would be high risk.
