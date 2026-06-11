# Research: sources/bpf-next/drivers/hid/bpf/progs/hid_report_helpers.h

Source group: `group-001855-031a3ec74fa1`
Grouped report: `Docs/researches/groups/group-001855-031a3ec74fa1_research.md`

## `sources/bpf-next/drivers/hid/bpf/progs/hid_report_helpers.h`

Generated header for composing HID report descriptors in BPF/HID programs. Its core role is to let source files build byte-accurate HID descriptor arrays with named macros instead of raw opcodes, while enforcing some compile-time range checking on immediate values.

Purpose:
- Provides descriptor-building macros for common HID items such as `Collection*`, `Input`, `Output`, `Feature`, `ReportId`, `ReportSize`, `ReportCount`, logical/physical min/max, `UsagePage_*`, `Usage_*`, `Unit*`, and a helper `FixedSizeVendorReport(bytes_)`.
- Encodes values into little-endian byte streams with `LE16`/`LE32`.
- Exposes a very large generated symbol table mapping HID Usage Pages and Usages to descriptor bytes.

Important symbols/configuration:
- `must_be(e, msg_)`: expression-safe `_Static_assert` wrapper; fails compilation if a constraint is false.
- `i4`, `i8`, `i16`, `i32`: range-checked integer encoders for HID short/long item payloads.
- `Collection(col_, ...)`, `CollectionPhysical`, `CollectionApplication`, `CollectionLogical`: emit open/close collection bytes around nested content.
- `PushPop(...)`: emits HID global-state push/pop.
- Bitfield flags for main items: `Const`, `Var`, `Arr`, `Abs`, `Rel`, `Null`, `Buff`.
- `FixedSizeVendorReport(bytes_)`: convenience macro to append a vendor-page padding input report with report ID `0xac`; comment explains it is used to preserve maximum report size so the kernel accepts larger incoming device reports.
- `UsagePage_Vendor(u_)`: validates vendor pages are in `0xff00` space.

Dependencies:
- Relies on kernel integer typedefs like `__u8`, `__u16`, `__u32`; this header is not standalone C.
- Uses C11 `_Static_assert`.
- Assumes inclusion context where macro expansion into comma-separated bytes is valid, typically static HID report descriptor arrays.

Integration role:
- Sits at the ABI-sensitive boundary between BPF HID programs and HID descriptor parsing: these macros directly define descriptor bytes consumed by the kernel HID stack.
- The generated usage constants reduce magic numbers and make descriptor authoring readable across many HID domains: generic desktop, keyboard, digitizer, sensors, haptics, power, barcode scanners, FIDO, etc.

Risks:
- Macro-only API means type safety is limited; misuse can still compile if values satisfy range checks but semantic HID rules are wrong.
- Variadic collection/push-pop macros depend on careful comma placement and nesting; expansion bugs are hard to debug because the output is raw bytes.
- Generated symbol volume is very large, which improves coverage but makes navigation and grep output noisy.
- `FixedSizeVendorReport(bytes_)` assumes `bytes_ - 1` is valid for `ReportCount`; no explicit guard here against zero/negative logical sizes beyond downstream range macros.
- The file is marked generated; manual fixes here would be overwritten.

Study notes:
- Read the top helper block first; it defines the actual “language” used by descriptor authors.
- Treat the remainder mainly as a generated lookup table of semantic names to HID usage encodings.
- For understanding real call sites, focus on how a descriptor array would sequence `UsagePage_*`, `Usage_*`, collection macros, report size/count, limits, then `Input`/`Output`/`Feature`.
- ABI-wise, every macro ultimately emits literal bytes, so byte order and range constraints are the most critical details.
