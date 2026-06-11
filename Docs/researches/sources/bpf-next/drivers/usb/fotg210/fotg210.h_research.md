# Research: sources/bpf-next/drivers/usb/fotg210/fotg210.h

Source group: `group-003413-625e614ba5b2`
Grouped report: `Docs/researches/groups/group-003413-625e614ba5b2_research.md`

## `sources/bpf-next/drivers/usb/fotg210/fotg210.h`

- Purpose: tiny shared integration header for the combined FOTG210 OTG block. It defines the top-level controller wrapper used by both host and gadget sides and exposes feature-gated probe/remove/init entry points.
- Important symbols/configuration:
  - `struct fotg210` holds `dev`, resource, base MMIO pointer, clock, regmap, and selected `gemini_port`.
  - `fotg210_vbus()` is the shared external VBUS-control hook used by gadget mode.
  - `#ifdef CONFIG_USB_FOTG210_HCD` / `CONFIG_USB_FOTG210_UDC` provide real declarations or stub no-op fallbacks.
- Dependencies/integration:
  - Included by both host and device drivers as their shared substrate.
  - Compile-time stubs let a common platform driver call host/device hooks without scattered `#ifdef`s.
- Risks:
  - The stubbed probe/remove helpers return success, so higher-level integration must not assume the feature actually exists merely because the call succeeded.
  - This file is intentionally thin; most behavioral contracts are implicit between the common wrapper and the host/device implementations.
- Study notes:
  - Use this as the “ownership boundary” header: it explains which resources are shared across the HCD and UDC halves.
