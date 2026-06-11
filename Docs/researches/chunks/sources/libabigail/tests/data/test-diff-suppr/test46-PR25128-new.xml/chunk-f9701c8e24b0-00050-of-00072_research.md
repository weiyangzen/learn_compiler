## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

Partial ABIXML test fixture for libabigail, representing the “new” ABI side of a kernel-derived comparison. The chunk is generated ABI metadata, not hand-written source: it records exported ELF symbols, C declarations, type IDs, sizes, member offsets, source file paths, and header provenance for Android common-mainline kernel objects.

Purpose: exercise ABI diff/suppression behavior against a large Linux kernel ABI surface. The visible chunk covers V4L2/media, power supply, and thermal subsystems, with declarations grouped by `<abi-instr>` per original compilation unit.

Important visible ABI areas:

- V4L2 controls in `v4l2-ctrls.c`: `struct v4l2_ctrl_config` layout, `v4l2_ctrl_*` creation/query/get/set/request/event APIs, and exported `v4l2_ctrl_sub_ev_ops`.
- V4L2 subdev/async/I2C/SPI helpers: exported APIs for subdevice initialization, notifier registration, async subdev matching, and bus-specific subdev creation.
- V4L2 clock helpers: `struct v4l2_clk`, `struct v4l2_clk_ops`, and exported clock registration/get/put/enable/disable/rate APIs.
- V4L2 common/media-controller/DV timings: pixel format helpers, media graph/source/pipeline helpers, videobuf2 type layouts, DV timing presets and validation/matching/EDID/colorimetry APIs.
- Trace ABI: exported V4L2 tracepoints such as `__tracepoint_vb2_v4l2_qbuf`.
- Power supply core: large ABI-visible layouts for `struct power_supply`, `power_supply_desc`, config, battery info, OCV table, LED trigger/classdev, thermal device types, plus registration/property/notifier/battery-info functions.
- Thermal core: exported thermal zone/cooling registration, binding, notification, update, netlink event, unregister, and lookup functions.
- Thermal helpers begins at `struct thermal_instance`, but the chunk ends mid-declaration.

Dependencies are encoded through type references and source paths: kernel headers under `include/media`, `include/linux`, `include/uapi/linux`, trace headers, videobuf2, media entity, I2C/SPI, device tree/fwnode, LED, power supply, and thermal APIs. Many `type-id-*` references point outside this chunk, so exact C type names for those references are not recoverable here.

Integration role: this file is ABI/binary-tooling test data. `function-decl` entries bind source-level declarations to `elf-symbol-id`; `class-decl`, `union-decl`, `enum-decl`, `typedef-decl`, pointer/qualified/function types define the ABI graph libabigail compares. Member `layout-offset-in-bits`, `size-in-bits`, enum values, parameter ordering, and return types are the meaningful test surface.

Risks and caveats:

- The chunk starts and ends inside XML content, so it is not independently well-formed.
- Manual edits are high risk because type IDs, declaration order, offsets, and symbol IDs must stay internally consistent.
- Bitfield-like offsets such as `is_private` at bit offset `31` and `synced/prepared/copied_timestamp` near bit offsets `31/30/29` are ABI-sensitive and easy to misread.
- Absolute source paths are fixture data; they should not be treated as local repository paths.
- Because this is generated ABI XML, source behavior cannot be inferred beyond exported signatures, struct layouts, enum values, and variable declarations visible here.

Study notes: follow `elf-symbol-id` for exported ABI symbols, then use parameter `type-id` and nearby `class-decl`/`function-type` definitions to reconstruct signatures. For layout-sensitive changes, compare `size-in-bits`, member offsets, enum values, and function pointer types rather than line numbers alone.
