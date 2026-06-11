# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/core/dc_link_exports.c

Source group: `group-001385-06a2601353a5`
Grouped report: `Docs/researches/groups/group-001385-06a2601353a5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/core/dc_link_exports.c`

- Purpose: thin export/translation layer for public DC link APIs. The file explicitly states policy: public `dc.h` entrypoints should land here, then delegate directly into internal link service code without adding behavior.
- Important symbols/configuration:
  - Public lookup helpers: `dc_get_link_at_index()`, `dc_get_edp_links()`, `dc_get_edp_link_panel_inst()`.
  - Generic link operations: `dc_link_detect()`, `dc_link_get_status()`, HPD enable/disable, AUX raw transfer, remote sink add/remove.
  - DP/eDP capability and control wrappers: DSC config update, automated test handling, test pattern programming, preferred link/training settings, FEC, LTTPR, tunneling bandwidth validation, PR/PSR/Replay/ALPM/backlight control.
  - I2C wrappers: `dc_get_oem_i2c_device()`, `dc_is_oem_i2c_device_present()`, `dc_submit_i2c()`, `dc_submit_i2c_oem()`.
  - Encoding-format helper: `dc_link_get_highest_encoding_format()` derives a public encoding enum from connector type, dongle type, and verified DP link capability.
- Dependencies visible here:
  - Almost every function forwards through `link->dc->link_srv` or `dc->link_srv`, so `link_service` is the real implementation boundary.
  - I2C wrappers use `dce_i2c_submit_command()` / `dce_i2c_oem_device_present()` from `dce/dce_i2c.h`.
  - Logic depends on public structs like `dc_link`, `dc_stream_state`, `dc_link_settings`, `link_training_settings`, `psr_config`, `aux_payload`, and various DP trace/state payloads.
- Integration role:
  - This is the stable outward-facing API surface for link-related functionality. It centralizes public linkage so callers do not need to know which internal module actually implements DP/eDP/HDCP/AUX/backlight/etc.
  - The file preserves layering: external code talks to `dc_*` / `dc_link_*`; internal link service implementations stay behind function pointers.
- Risks and sharp edges:
  - Thin wrappers mean little validation. For example, `dc_submit_i2c()` indexes `dc->links[link_index]` with no visible bounds or null check, unlike `dc_get_link_at_index()`.
  - Many wrappers assume `link`, `dc`, `link_srv`, `ddc`, and service methods are non-null; misuse crashes fast.
  - `dc_get_edp_link_panel_inst()` returns `true` for any eDP signal after enumeration, even if the exact link was not found in the collected list.
  - `dc_link_get_highest_encoding_format()` has an empty HDMI branch and otherwise falls back to `DC_LINK_ENCODING_UNSPECIFIED`; callers must not assume broader coverage.
- Study notes:
  - Treat this file as an API index. The names map almost one-to-one to internal service methods and reveal the supported link feature set in this subset.
  - When tracing behavior, the next step is usually “find the corresponding `link_srv->...` implementation,” not more logic in this file.
  - The file policy comment is important: changes here should stay translation-only unless the architecture itself changes.
