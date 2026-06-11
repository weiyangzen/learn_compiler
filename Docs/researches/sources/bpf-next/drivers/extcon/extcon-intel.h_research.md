# Research: sources/bpf-next/drivers/extcon/extcon-intel.h

Source group: `group-001284-1dfbef13e74a`
Grouped report: `Docs/researches/groups/group-001284-1dfbef13e74a_research.md`

## `sources/bpf-next/drivers/extcon/extcon-intel.h`
- Purpose: tiny shared header defining Intel-specific USB ID / RID classifications for the Intel extcon drivers.
- Important symbols: `enum extcon_intel_usb_id` with `INTEL_USB_ID_GND`, `INTEL_USB_ID_FLOAT`, and RID A/B/C values.
- Integration/study notes: this is the minimal ABI between the CHT WC and Merrifield drivers and whatever interprets their USB-ID states.
