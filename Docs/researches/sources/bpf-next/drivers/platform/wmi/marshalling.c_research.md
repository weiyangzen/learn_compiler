# Research: sources/bpf-next/drivers/platform/wmi/marshalling.c

Source group: `group-003078-3f3d703010e1`
Grouped report: `Docs/researches/groups/group-003078-3f3d703010e1_research.md`

## `sources/bpf-next/drivers/platform/wmi/marshalling.c`
- Purpose: converts ACPI objects/packages into packed WMI buffers and converts WMI UTF-16-like string buffers back into ACPI ASCII strings.
- Important symbols: `wmi_adjust_buffer_length()`, `wmi_obj_transform_simple()`, `wmi_unmarshal_acpi_object()`, `wmi_marshal_string()`. Layout rules: integers become 32-bit LE, strings become `struct wmi_string` with UTF-16LE chars plus terminating NUL, buffers copy raw.
- Integration role: used by `core.c` for modern `wmidev_invoke_*`, `wmidev_query_block`, and event unmarshalling; exported for KUnit with `EXPORT_SYMBOL_IF_KUNIT`.
- Dependencies: ACPI object model, alignment helpers, overflow-safe size math, `struct wmi_string` from `<linux/wmi.h>`.
- Risks: nested packages are unsupported and return protocol errors; ACPI strings are forced to ASCII on marshal-back, so non-ASCII content is rejected. The 8-byte alignment guarantee relies on rounded allocation size when `ARCH_KMALLOC_MINALIGN < 8`.
- Study notes: the code is very layout-sensitive; the companion KUnit tests are the best executable documentation for expected byte sequences and failure modes.
