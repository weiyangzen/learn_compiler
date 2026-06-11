# Research: sources/bpf-next/net/bluetooth/hidp/Kconfig

Source group: `group-004033-743e287887f6`
Grouped report: `Docs/researches/groups/group-004033-743e287887f6_research.md`

## `sources/bpf-next/net/bluetooth/hidp/Kconfig`
This is the Kconfig entry for Bluetooth HIDP support.

- Purpose: define `CONFIG_BT_HIDP` as a tristate kernel/module option.
- Important configuration:
  - `depends on BT_BREDR && HID`: HIDP is only available when classic Bluetooth and HID core are enabled.
  - Help text clarifies it provides the transport for Bluetooth HID Profile devices.
- Integration role: gates compilation of the HIDP transport layer and its user/kernel ABI.
- Risks:
  - No LE-only support path here; HIDP is tied to BR/EDR.
- Study notes:
  - Build enablement is straightforward; behavior comes entirely from the C sources.
