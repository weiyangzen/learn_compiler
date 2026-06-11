# Research: sources/bpf-next/arch/mips/cavium-octeon/octeon-platform.c

Source group: `group-000770-5b784afb3a04`
Grouped report: `Docs/researches/groups/group-000770-5b784afb3a04_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/octeon-platform.c`
- Purpose: platform-device publication and DT fixup layer for Octeon boards, including USB controller setup, RNG registration, and substantial runtime pruning/patching of built-in DTs.
- Important symbols: USB helpers `octeon2_usb_*`, EHCI/OHCI device init hooks, RNG init `octeon_rng_device_init`, DT mutators `octeon_fdt_set_phy`, `octeon_fdt_set_mac_addr`, `octeon_prune_device_tree`, `octeon_fill_mac_addresses`, and `octeon_publish_devices`.
- Dependencies/config: guarded heavily by `CONFIG_USB`; uses libfdt in-place editing, board detection via `cvmx_sysinfo_get()->board_type`, bootloader metadata via `octeon_bootinfo`, and helper-board PHY lookup APIs.
- Integration role: adapts generic/built-in DT descriptions to the actual board, bootbus layout, PHY wiring, MAC address inventory, USB clocking, CF/LED presence, and then populates platform devices from the edited tree.
- Risks: many board/model-specific hard-coded cases; in-place DT rewrites assume property sizes/layouts already match; USB clock startup is reference-counted globally and shared by EHCI/OHCI.
- Study notes: this file is the main bridge between bootloader-provided facts and Linux’s device model; read pruning logic together with `device_tree_init` in `setup.c`.
