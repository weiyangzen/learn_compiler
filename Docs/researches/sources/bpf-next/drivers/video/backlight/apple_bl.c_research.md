# Research: sources/bpf-next/drivers/video/backlight/apple_bl.c

Source group: `group-003474-73519c095d96`
Grouped report: `Docs/researches/groups/group-003474-73519c095d96_research.md`

## `sources/bpf-next/drivers/video/backlight/apple_bl.c`
- Legacy Apple laptop backlight driver that triggers firmware SMIs through chipset-specific I/O ports instead of programming a normal backlight controller directly.
- Core design: selects either `intel_chipset_data` or `nvidia_chipset_data` based on PCI host vendor, sanity-checks brightness responsiveness, reserves the raw I/O port range, then registers a `BACKLIGHT_PLATFORM` device whose ops call `outb()/inb()`.
- Risks/study notes: highly platform-specific and intentionally “icky”; correctness depends on ACPI selecting vendor backlight mode and on firmware still honoring these SMI commands, so this is mostly interesting as a compatibility shim rather than a reusable driver pattern.
