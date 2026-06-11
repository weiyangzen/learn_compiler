# Research: sources/bpf-next/drivers/hid/hid-dr.c

Source group: `group-001858-332f8dbfe26e`
Grouped report: `Docs/researches/groups/group-001858-332f8dbfe26e_research.md`

## `sources/bpf-next/drivers/hid/hid-dr.c`
- Purpose / integration: DragonRise quirk driver that fixes a broken joystick report descriptor for product `0x0011` and installs custom rumble support for product `0x0006`.
- Important symbols / dependencies: `pid0011_rdesc_fixed` is a full replacement descriptor guarded by `PID0011_RDESC_ORIG_SIZE`; `drff_init()`/`drff_play()` implement memless FF when `CONFIG_DRAGONRISE_FF` is enabled; `dr_input_mapping()` restores older axis mapping behavior for reused HID usages.
- Risks: force-feedback setup assumes the first output report/field has at least seven values and the expected device-specific layout; descriptor replacement only happens when size matches exactly, so firmware variants can bypass the fix.
- Study notes: the long comment describing the original bad descriptor is the key to understanding why the replacement exists; compare it directly with `pid0011_rdesc_fixed`.
