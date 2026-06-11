# Research: sources/bpf-next/drivers/gpu/drm/drm_mipi_dsi.c

Source group: `group-001634-21f1fe5a6014`
Grouped report: `Docs/researches/groups/group-001634-21f1fe5a6014_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_mipi_dsi.c`
Purpose: DRM core implementation of the MIPI-DSI bus, DSI device/host registration, driver binding, packet construction, and a large helper surface for generic/DCS command traffic.

Important symbols/configuration:
- `mipi_dsi_bus_type` defines the bus name, `.match`, `.uevent`, and generic PM ops; initialized via `postcore_initcall(mipi_dsi_bus_init)`.
- Device lifecycle: `mipi_dsi_device_alloc()`, `mipi_dsi_device_add()`, `mipi_dsi_device_register_full()`, `mipi_dsi_device_unregister()`, plus managed wrappers.
- Host lifecycle: global `host_list` protected by `host_lock`; `mipi_dsi_host_register()` auto-creates child DSI devices from OF children with `reg`; `mipi_dsi_host_unregister()` detaches/unregisters all children.
- Transport core: `mipi_dsi_attach()/detach()`, `mipi_dsi_device_transfer()`, `mipi_dsi_create_packet()`, packet classifiers `mipi_dsi_packet_format_is_short/long()`.
- Command helpers: generic read/write, DCS read/write, DSC/PPS helpers, brightness/power/display control helpers, and many `_multi()` accumulative-error wrappers.

Dependencies:
- Linux device model, OF/device tree, PM runtime, and kernel driver core.
- DRM headers for DSI ABI and DSC (`drm_mipi_dsi.h`, `drm_dsc.h`).
- `video/mipi_display.h` for command/data type constants.
- OF-dependent enumeration is compiled behind `CONFIG_OF`; DSI-bus lookup helpers interoperate with DT graphs elsewhere.

Integration role:
- Core glue between DSI host controller drivers and DSI peripheral/panel drivers.
- Exposes exported symbols for module drivers to create/register devices, attach, and send MIPI commands without reimplementing protocol framing.
- Bridges DT-described DSI topology into runtime devices and Linux driver binding.

Risks:
- `mipi_dsi_device_register_full()` rejects channels `> 3`; callers must validate virtual channel assumptions.
- `mipi_dsi_device_add()` failure path does `kfree(dsi)` after `device_initialize()`, while normal release goes through `mipi_dsi_dev_release()`; this path is subtle and worth checking against device-core ownership expectations.
- `_multi()` helpers mutate `ctx->dsi` in dual-channel wrappers; callers must treat `ctx` as single-threaded state.
- `mipi_dsi_detach()` clears `attached` before calling host `detach`; failed host detach leaves software state detached.
- Many legacy helpers are explicitly deprecated in favor of `_multi()` variants; new code should avoid older entry points.

Study notes:
- The file is split into three layers: bus/device management, low-level packet/transfer logic, and high-level protocol helpers.
- `mipi_dsi_create_packet()` is the main ABI-relevant framing function: header byte 0 packs channel/type, long packets encode `tx_len` in bytes 1-2, short packets inline up to two params.
- `drm_mipi_dsi_get_input_bus_fmt()` is a small but important bridge/helper for host pixel-format negotiation.
