# Research: sources/bpf-next/drivers/usb/host/xhci.h

Source group: `group-003441-4561c2c204fb`
Grouped report: `Docs/researches/groups/group-003441-4561c2c204fb_research.md`

## `sources/bpf-next/drivers/usb/host/xhci.h`
- Purpose: central xHCI ABI and driver contract header. It defines register layouts, TRB/context formats, software state structures, quirk bits, inline register helpers, debug decoders, and cross-file function prototypes.
- Important symbols/configuration:
  - Hardware register/ABI structs: `xhci_cap_regs`, `xhci_op_regs`, `xhci_run_regs`, `xhci_intr_reg`, `xhci_port_regs`, `xhci_doorbell_array`.
  - Context/TRB formats: `xhci_slot_ctx`, `xhci_ep_ctx`, `xhci_input_control_ctx`, `xhci_stream_ctx`, `union xhci_trb`, completion-code constants, TRB type constants.
  - Core runtime structs: `xhci_hcd`, `xhci_virt_device`, `xhci_virt_ep`, `xhci_ring`, `xhci_td`, `xhci_command`, `xhci_interrupter`, bandwidth tables and TT bookkeeping.
  - Quirk surface: `xhci_hcd::quirks` bit assignments (`XHCI_EP_LIMIT_QUIRK`, `XHCI_SW_BW_CHECKING`, `XHCI_ZERO_64B_REGS`, `XHCI_SG_TRB_CACHE_SIZE_QUIRK`, etc.) materially steer behavior in `xhci.c`.
  - Inline helpers with semantic weight: `hcd_to_xhci()`, `xhci_hcd_is_usb3()`, `xhci_link_chain_quirk()`, `xhci_read_64()/write_64()`, `xhci_urb_suitable_for_idt()`, and debug decoders such as `xhci_decode_trb()`.
- Dependencies:
  - Includes USB core headers and xHCI-specific companion headers (`xhci-ext-caps.h`, `pci-quirks.h`, `xhci-port.h`, `xhci-caps.h`).
  - Assumes Linux kernel bitfield, endian, timer, HCD, radix tree, DMA, and completion primitives.
- Integration role:
  - Shared contract for all xHCI implementation files; this header defines both the hardware-facing memory layout and the internal state model that other translation units mutate.
  - The prototypes expose subsystem boundaries: memory/context management, command/ring building, hub handling, PM, interrupts, and sideband/device-bandwidth queries.
- Risks:
  - Many structs are hardware-layout-sensitive; incorrect size/alignment or bit definitions would corrupt MMIO/DMA protocol.
  - The header centralizes software shadow state that may diverge from hardware state by design; callers must honor comments about latency and ownership.
  - Quirk proliferation makes it easy to add incompatible behavior if new code ignores helper predicates such as `xhci_link_chain_quirk()` or HCD/USB2/USB3 role helpers.
- Study notes:
  - Treat this as the vocabulary for the whole subsystem. Understanding endpoint index/flag conventions, ring/TRB encoding, and `xhci_hcd` state fields makes `xhci.c` much easier to follow.
  - The inline decode helpers are valuable for reverse-mapping logs/trace output to hardware state.
