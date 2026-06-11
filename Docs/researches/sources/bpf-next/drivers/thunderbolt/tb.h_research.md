# Research: sources/bpf-next/drivers/thunderbolt/tb.h

Source group: `group-003370-88344d7786c5`
Grouped report: `Docs/researches/groups/group-003370-88344d7786c5_research.md`

## `sources/bpf-next/drivers/thunderbolt/tb.h`
- Purpose: primary internal interface for the Thunderbolt driver subset. Defines core data structures, inline topology helpers, public function prototypes, constants, and feature/quirk flags shared across the implementation files.
- Important symbols/configuration:
  - Core structs: `tb_nvm`, `tb_switch_tmu`, `tb_switch`, `tb_bandwidth_group`, `tb_port`, `usb4_port`, `tb_retimer`, `tb_path_hop`, `tb_path`, `tb_cm_ops`.
  - Key enums/constants: `enum tb_nvm_write_ops`, `TB_SWITCH_MAX_DEPTH`, `USB4_SWITCH_MAX_DEPTH`, `enum tb_switch_tmu_mode`, CL/wake bitmasks, `TB_AUTOSUSPEND_DELAY`, HopID/path limits.
  - Feature flags/quirks: `QUIRK_FORCE_POWER_LINK_CONTROLLER`, `QUIRK_NO_CLX`, `QUIRK_KEEP_POWER_IN_DP_REDRIVE`.
  - Inline topology helpers such as `tb_upstream_port()`, `tb_is_upstream_port()`, `tb_route()`, `tb_port_at()`, `tb_port_has_remote()`, `tb_downstream_route()`, `tb_for_each_port_on_path`, `tb_for_each_upstream_port_on_path`.
  - Inline config-space accessors `tb_sw_read/write()` and `tb_port_read/write()` enforce unplug checks centrally.
- Dependencies/integration:
  - Pulls in Linux device, PCI, UUID, NVMEM, and Thunderbolt headers plus local `tb_regs.h`, `ctl.h`, `dma_port.h`.
  - Declares the cross-file contracts used by `tb.c`, `switch.c`, `retimer.c`, and USB4/LC/NVM/tunnel subsystems.
  - Exposes device-type identity helpers for switch/retimer/USB4-port objects, which the rest of the code uses for safe casting and child traversal.
- Risks:
  - This header is effectively the internal ABI of the Thunderbolt subsystem; field ordering, semantics, and helper behavior affect many translation units.
  - Several helpers encode topology assumptions compactly, especially route/port math and path iteration macros; misuse can cause subtle traversal bugs.
  - Many function contracts rely on caller-held `tb->lock` or runtime-PM state, but the header mostly documents that informally.
- Study notes:
  - Use `struct tb_switch` and `struct tb_port` comments as the map for reading the `.c` files; most runtime behavior revolves around their state fields.
  - The inline helpers define the mental model: routers are identified by route strings, ports are walked by route/depth, and “upstream/downstream” is structural rather than protocol-specific.
