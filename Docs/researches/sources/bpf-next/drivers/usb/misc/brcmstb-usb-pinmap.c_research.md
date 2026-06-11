# Research: sources/bpf-next/drivers/usb/misc/brcmstb-usb-pinmap.c

Source group: `group-003443-495f890b0d06`
Grouped report: `Docs/researches/groups/group-003443-495f890b0d06_research.md`

## `sources/bpf-next/drivers/usb/misc/brcmstb-usb-pinmap.c`
- Purpose: platform driver that mirrors Broadcom USB override-register bits to GPIOs and mirrors selected GPIO inputs back into the same register block.
- Important symbols/config: `struct in_pin`, `struct out_pin`, and `struct brcmstb_usb_pinmap_data` model GPIO/register mappings; DT properties are `brcm,in-functions`, `brcm,in-masks`, `brcm,out-functions`, and `brcm,out-masks`; `sync_all_pins()` performs initial register/GPIO synchronization.
- Dependencies: platform resources, MMIO via `devm_ioremap()`, GPIO consumer API, OF property parsing, and IRQs from both the platform device and GPIO lines.
- Integration role: binds to `compatible = "brcm,usb-pinmap"`, allocates packed per-pin metadata, programs override enable bits, and installs one MMIO-origin IRQ handler plus one GPIO IRQ per input pin.
- Risks: `brcmstb_usb_pinmap_ovr_isr()` never increments `pout`, so it repeatedly checks only the first output pin; some error logs reference `pin->name`/`pout->name` before those names are populated or use the wrong variable; `devm_ioremap()` is older-style mapping rather than `devm_ioremap_resource()`, so resource validation is minimal.
- Study notes: masks are positional, not derived, so DT authoring must match the hardware register layout exactly; output-pin change acknowledgment is a set-then-clear pulse using `clr_changed_mask`.
