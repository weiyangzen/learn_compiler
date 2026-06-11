# Research: sources/bpf-next/drivers/acpi/bgrt.c

Source group: `group-001031-c2b46ce883b1`
Grouped report: `Docs/researches/groups/group-001031-c2b46ce883b1_research.md`

## `sources/bpf-next/drivers/acpi/bgrt.c`
- Minimal BGRT support: parses the ACPI Boot Graphics Resource Table through `acpi_parse_bgrt()`, maps the boot logo image memory, and exposes metadata plus a binary `image` file under an `acpi/bgrt` kobject.
- Important symbols are the `BGRT_SHOW()` macro-generated attributes, `bin_attr_image`, and globals from `linux/efi-bgrt.h` such as `bgrt_tab` and `bgrt_image_size`.
- Integration/risk notes: depends on `acpi_kobj` from ACPI core and EFI BGRT parsing; there is only init-time setup here, so failures just suppress exposure, and there is no teardown path visible for the mapped image because this is effectively boot-lifetime state.
