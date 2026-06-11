# Research: sources/bpf-next/drivers/usb/cdns3/cdnsp-gadget.h

Source group: `group-003399-aed1088a57a0`
Grouped report: `Docs/researches/groups/group-003399-aed1088a57a0_research.md`

## `sources/bpf-next/drivers/usb/cdns3/cdnsp-gadget.h`
- Purpose: core ABI header for the `cdnsp` gadget driver. It defines controller registers, TRB formats, endpoint/slot/context layouts, ring/segment/request/device structures, constants, flags, and cross-file function prototypes.
- Important symbols/config: register structs (`cdnsp_cap_regs`, `cdnsp_op_regs`, `cdnsp_port_regs`, `cdnsp_intr_reg`, `cdnsp_run_regs`), context structs (`cdnsp_slot_ctx`, `cdnsp_ep_ctx`, `cdnsp_input_control_ctx`), ring/TRB structs (`cdnsp_ring`, `cdnsp_segment`, `cdnsp_td`, `union cdnsp_trb`), endpoint/device structs (`cdnsp_ep`, `cdnsp_device`), and dense bitfield macros for `PORTSC`, command/status, stream IDs, TRB fields/types, completion codes, and controller state.
- Dependencies: Linux USB gadget and IRQ headers, IO helpers, and any source file implementing the declared memory/ring/controller helpers.
- Integration role: shared contract for nearly every file in this subset. It is both the software object model and the hardware MMIO/TRB ABI description.
- Risks: this file encodes many hardware semantics in macros; mistakes in bit definitions would corrupt controller behavior everywhere. There are a few naming/typo hazards (`EP_DIS_IN_RROGRESS`) and mixed software/hardware endpoint state concepts (`ep_state` flags vs endpoint context state bits). It also exposes packed register layouts that must stay aligned with hardware.
- Study notes: this is the anchor file for the subset. Read `struct cdnsp_device`, `struct cdnsp_ep`, `struct cdnsp_ring`, and the TRB/endpoint-state macros first; most other files are implementations over these definitions.
