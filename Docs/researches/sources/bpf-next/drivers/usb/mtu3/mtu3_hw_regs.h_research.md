# Research: sources/bpf-next/drivers/usb/mtu3/mtu3_hw_regs.h

Source group: `group-003445-66b9937aaa37`
Grouped report: `Docs/researches/groups/group-003445-66b9937aaa37_research.md`

## `sources/bpf-next/drivers/usb/mtu3/mtu3_hw_regs.h`
- Purpose: consolidated register offsets and bitfield macros for MTU3 device, endpoint, USB2/USB3 MAC, IPPC, QMU, and capability registers.
- Important symbols: register namespaces (`U3D_*`, `SSUSB_*`), endpoint CSR helpers, QMU interrupt/address helpers, device speed/address macros, LTSSM/common USB interrupt bits, and IP power/reset/port control fields.
- Dependencies/integration: foundational ABI for all MTU3 C files; newer hardware compatibility is partly expressed through paired old/new field helpers like `TX_MAX_PKT`/`RX_MAX_PKT`.
- Risks/study notes: correctness of nearly every hardware operation depends on these definitions; some fields are write-one-to-clear or mode-sensitive, so misuse in callers would be subtle.
