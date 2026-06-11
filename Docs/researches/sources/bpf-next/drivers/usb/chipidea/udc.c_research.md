# Research: sources/bpf-next/drivers/usb/chipidea/udc.c

Source group: `group-003401-9454a23e155f`
Grouped report: `Docs/researches/groups/group-003401-9454a23e155f_research.md`

## `sources/bpf-next/drivers/usb/chipidea/udc.c`
Purpose: main ChipIdea USB Device Controller driver implementing gadget-side endpoint management, transfer descriptor programming, control-transfer handling, IRQ handling, and gadget registration/lifecycle.

Important symbols/configuration:
- Hardware helpers: `hw_device_state`, `hw_ep_flush`, `hw_ep_enable/disable`, `hw_ep_prime`, `hw_ep_set_halt`, `hw_usb_reset`, `hw_usb_set_address`.
- Transfer descriptor pipeline: `add_td_to_list`, `prepare_td_for_non_sg`, `prepare_td_for_sg`, `_hardware_enqueue`, `_hardware_dequeue`, `reprime_dtd`.
- SG/bounce handling for short-packet-limited hardware: `sglist_get_invalid_entry`, `sglist_do_bounce`, `sglist_do_debounce`.
- Endpoint/gadget ops tables: `usb_ep_ops`, `usb_gadget_ops`.
- IRQ/control path: `isr_reset_handler`, `isr_setup_packet_handler`, `isr_tr_complete_handler`, `udc_irq`.
- Startup/teardown: `init_eps`, `destroy_eps`, `ci_udc_start/stop`, `udc_start`, `ci_hdrc_gadget_init/destroy`.

Dependencies/integration:
- Depends heavily on ChipIdea core register accessors/macros from `ci.h`, `bits.h`, OTG helpers, and Linux gadget APIs.
- Integrates with runtime PM, USB PHY, OTG FSM, pinctrl, DMA pools, scatterlists, and the gadget UDC core (`usb_add_gadget_udc`, `usb_udc_vbus_handler`).
- `ci_hdrc_gadget_init()` installs a role driver (`ci_role_driver`) used by the broader ChipIdea dual-role framework.

Risks:
- Very concurrency-sensitive: many lock drop/reacquire sections around callbacks and gadget driver hooks.
- Hardware revision quirks are embedded (`CI_REVISION_22`, `24`, short packet limits), so behavior is revision-dependent.
- DMA/TD lifetime is subtle: pending TD freeing is intentionally delayed one descriptor to avoid hardware use-after-free.
- SG support has strict alignment/bounce assumptions; unsupported SG patterns fail early.
- Control endpoint path nukes previous EP0 traffic aggressively; unexpected setup/data overlap could be hard to debug.

Study notes:
- Read as three layers: low-level register ops, TD queue construction, then gadget/ISR glue.
- EP0 logic is special: direction flips, status-phase queuing, and standard-request short-circuiting happen here instead of in gadget drivers.
- Power-management hooks (`udc_suspend/resume`) use `OP_ENDPTLISTADDR` as a power-loss sentinel.
