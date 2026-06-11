# Research: sources/bpf-next/include/linux/usb/cdc_ncm.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/usb/cdc_ncm.h`
Purpose: shared CDC NCM/MBIM data-plane definitions and helper API for usbnet-style drivers. Important symbols are altsetting constants, NTB/datagram/timer sizing macros, driver flags (`CDC_NCM_FLAG_*`, `CDC_MBIM_FLAG_*`), MBIM detection macros, large `struct cdc_ncm_ctx`, and bind/tx/rx/verify helpers. Dependencies include USB CDC descriptor types, `usbnet`, sk_buffs, hrtimers, and tasklets; it integrates class-spec packet framing with Linux netdev paths. Risks/study notes: framing limits and timer heuristics are performance-critical, flexible union state (`delayed_ndp16/32`) depends on `is_ndp16`, and mis-sizing MTU/datagram parameters can break aggregation.
