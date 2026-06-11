## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_device_routes/pxie-6738.c`
- Purpose: generated board-specific legality table for signal routing on the `pxie-6738`; it declares which NI signals may drive each destination signal.
- Important symbols: `ni_pxie_6738_device_routes` (`struct ni_device_routes`), per-destination `struct ni_route_set[]`, `0` sentinels terminating both each `.src` list and the overall `.routes` list.
- Visible routing shape:
  - `NI_PFI(0..7)` can output trigger lines, counter source/gate/arm/internal/sample signals, AO/DI/DO timing signals, `NI_10MHzRefClock`, `NI_ChangeDetectionEvent`, `NI_WatchdogExpiredEvent`.
  - `TRIGGER_LINE(0..7)` can be driven from `NI_PFI(0..7)` plus many counter and subsystem signals; unlike PFI outputs they also accept `NI_CtrZ(*)`.
  - Counter inputs (`NI_CtrSource/Gate/Aux/A/B/Z/ArmStartTrigger/SampleClock`) accept broad cross-routing from PFI, trigger lines, peer counter signals, and timing bases; `NI_CtrSource(*)` additionally exposes `PXI_Clk10`, `NI_20MHzTimebase`, `NI_100MHzTimebase`, `NI_100kHzTimebase`.
  - AO/DI/DO routes include distinct clock, timebase, start, pause, and reference-trigger destinations.
  - `NI_WatchdogExpirationTrigger` is notably narrow: only trigger lines are allowed sources.
- Dependencies: `../ni_device_routes.h` for route structs/macros, `"all.h"` for cross-file extern aggregation, NI signal macros from shared headers.
- Integration role: this is one element of the generated NI device-route catalog; runtime code can use it to validate whether a requested route is legal for this exact board before attempting register programming.
- Risks:
  - Hand-editing is discouraged and likely brittle because the file is generated and highly repetitive.
  - Sentinel correctness matters; a missing trailing `0` would corrupt iteration.
  - Legal-route presence here does not show the actual register encoding; that comes from family route-value tables elsewhere.
- Study notes: treat this as a capability matrix, not implementation logic. The interesting question for deeper study is which family register table this board maps onto at runtime.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_route_values.c`
- Purpose: central registry of per-family route-value tables.
- Important symbols: `ni_all_route_values[]` contains `&ni_660x_route_values`, `&ni_eseries_route_values`, `&ni_mseries_route_values`, followed by `NULL`.
- Dependencies: `ni_route_values.h` for `struct family_route_values`; `ni_route_values/all.h` for extern declarations.
- Integration role: consumers can iterate this array to find register encodings for a hardware family; the tools also rely on it when exporting data.
- Risks: omission or wrong ordering of a family table would silently hide data from generators or runtime lookup; `NULL` terminator is required for iteration.
- Study notes: this file is only an index layer; the substance lives in the family-specific `.c` files.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_route_values.h`
- Purpose: shared ABI for NI route-value tables and the marker macros used inside them.
- Important symbols/configuration:
  - `B(x)`: converts a global NI signal constant into a dense table index by subtracting `NI_NAMES_BASE`.
  - `V(x)`, `I(x)`, `U(x)`: tag a register value as valid/tested, implemented-but-needing-test, or unimplemented.
  - `NI_ROUTE_VALUE_EXTERNAL_CONVERSION`: compile-time mode switch. Without it, `register_type` is `u8` and `I()` collapses to `V()`. With it, extra marker bits are preserved in `u16`, and `MARKED_V/I/U` become available.
  - `UNMARK(x)`: strips marker bits.
  - `Gi_SRC(val, subsel)`: encodes an M-series subselect bit into a counter source value.
  - `struct family_route_values { const char *family; const register_type register_values[NI_NUM_NAMES][NI_NUM_NAMES]; }`.
- Dependencies: `<linux/comedi.h>` for NI signal constants and sizes, `<linux/types.h>` for `u8/u16`.
- Integration role: defines the in-memory format used both by kernel-side route tables and by the conversion tooling.
- Risks:
  - Header guard macro is misspelled as `NI_ROUTINT`; harmless if consistent, but surprising.
  - Marker semantics differ between normal and external-conversion builds; code must know which mode it is in.
  - `Gi_SRC` assumes bit layout knowledge that is only valid for some hardware families.
- Study notes: this header is the key to understanding why tooling includes the same tables under a different compile mode.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_route_values/all.h`
- Purpose: generated extern header for all family route-value tables.
- Important symbols: externs for `ni_660x_route_values`, `ni_eseries_route_values`, `ni_mseries_route_values`.
- Dependencies: includes `../ni_route_values.h`.
- Integration role: lets the aggregator and any other translation unit reference family tables without duplicating declarations.
- Risks: generated list must stay in sync with actual family files; stale externs would fail build or hide new families.
- Study notes: very thin glue layer, but part of the generation pipeline contract.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_route_values/ni_660x.c`
- Purpose: family register-encoding table for NI 660x routing muxes.
- Important symbols:
  - `ni_660x_route_values` with `.family = "ni_660x"`.
  - Sparse designated initializer indexed as `[B(dest)][B(src)] = I(...)/U(...)`.
  - Extensive comments capturing ambiguous encodings such as `/* or 1 */` and unsupported paths.
- Visible content:
  - PFI outputs are very sparse and mostly expose direct counter-derived outputs (`NI_CtrInternalOutput`, `NI_CtrGate`, `NI_CtrSource`) to specific PFI pins.
  - `NI_CtrSource(0..7)` tables are mostly `U(...)`, explicitly documenting unimplemented source choices including PFI pins, trigger lines, timebases, and `NI_LogicLow`.
  - `NI_CtrGate(0..7)` and `NI_CtrAux(0..7)` are much richer and include PFI inputs, trigger lines, peer counter signals, and logic low.
- Dependencies: shared header/macros in `../ni_route_values.h`, extern header `all.h`, NI signal constants from `comedi.h`.
- Integration role: maps a legal route to the register selector value needed on 660x-family hardware.
- Risks:
  - Many routes are marked `U`, so legality and encodability are different concepts.
  - Comments show unresolved encoding ambiguity; consumers should not overstate certainty.
  - Sparse initialization means missing entries are implicit zero, which means “no mapping recorded,” not necessarily “hardware impossible.”
- Study notes: 660x is heavily counter-centric. This table preserves hardware knowledge and uncertainty, not just clean final answers.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_route_values/ni_eseries.c`
- Purpose: family register-encoding table for E-series DAQ-STC routing.
- Important symbols:
  - `ni_eseries_route_values` with `.family = "ni_eseries"`.
  - Uses named constants like `NI_PFI_OUTPUT_AI_START1`, `NI_RTSI_OUTPUT_RTSI_OSC`, which tie the table to chip-specific encodings.
  - File-level note: `TRIGGER_LINE(6)` is generally not connected to `RTSI(6)` on E-series.
- Visible routing shape:
  - PFI outputs are narrow, dedicated outputs for AI/AO/counter signals.
  - `TRIGGER_LINE(0..6)` are multiplexed RTSI-like backplane outputs fed by `NI_RTSI_BRD(*)`, counter signals, AI/AO triggers, and `NI_RGOUT0`.
  - `NI_RTSI_BRD(0..3)` can be driven from trigger lines and select special signals such as `PXI_Star`, `NI_AI_STOP`, or `NI_AI_SampleClock`.
  - Many acquisition/control destinations (`NI_CtrSource`, `NI_AI_*Timebase`, `NI_AI_ReferenceTrigger`, `NI_AO_PauseTrigger`, etc.) are present only as `U(...)`.
- Dependencies: `../ni_route_values.h`, `all.h`, route/board constants from shared NI headers.
- Integration role: provides the route-selector encodings for older DAQ-STC based boards and documents discrepancies between manuals and working examples.
- Risks:
  - Multiple notes call out disagreement between MHDDK examples and DAQ-STC docs, especially around AO start routing.
  - Many entries are “not currently implemented in ni modules”; runtime support may lag known hardware capability.
  - `PXI_Star` and `TRIGGER_LINE(6)` have caveats that can mislead if the table is read as universally symmetric.
- Study notes: this file is as much a hardware knowledge base as code. Comments are part of the data.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/ni_route_values/ni_mseries.c`
- Purpose: family register-encoding table for M-series routing, including DAQ-STC2-era extensions.
- Important symbols/configuration:
  - `ni_mseries_route_values` with `.family = "ni_mseries"`.
  - `Gi_SRC(...)` is used in counter-source encodings to represent subselect state.
  - File-level `GATE SELECT NOTE` says `CtrAux` and `CtrArmStartTrigger` values are undocumented and inferred.
- Visible routing shape:
  - PFI outputs (`NI_PFI(0..15)`) are broad and near-identical, exposing trigger lines, counter signals, AI/AO timing, digital timing, frequency output, comparison events, SCXI trigger, strobe, and `NI_PFI_DO`.
  - Trigger lines act as shared backplane outputs from RTSI-board lines, counter signals, AI/AO triggers, ref clock, and `NI_RGOUT0`.
  - `NI_RTSI_BRD(0..3)` outputs are sourced from selected PFI, counter, AI/AO pause, frequency, and comparison signals.
  - Counter source/gate/aux/A/B/Z/armstart tables show a mix of documented mappings and explicit guesses.
  - AI/AO/DI/DO tables are richer than E-series, including `NI_AnalogComparisonEvent`, `NI_SCXI_Trig1`, `NI_CaseGround`, and extra digital timing paths.
- Dependencies: same route-value framework plus many NI signal constants/macros referenced by name.
- Integration role: this is the most feature-rich family table and likely backs boards like the generated PXIe routes when their family is M-series-like.
- Risks:
  - Repeated comments label several mappings as guesses derived from NI-MAX or examples, not formal docs.
  - Some values exceed 31 because M-series uses broader selector spaces and subselect composition.
  - Like other tables, `U(...)` marks known-but-unimplemented paths; absence of runtime support is intentional in many places.
- Study notes: read this table alongside the comments; the uncertainty annotations are critical for any modification or bug investigation.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/tools/Makefile`
- Purpose: orchestration entrypoint for regenerating CSV and C artifacts for NI routing tables.
- Important targets:
  - `everything`: runs `csv-files`, `c-files`, and `csv-blank`.
  - `csv-files`: compiles/export current C tables into `ni_values.py`, then CSV.
  - `c-files`: regenerates C files from CSV via `convert_csv_to_c.py --route_values --device_routes`.
  - `csv-blank`: emits a blank route spreadsheet.
  - `clean-partial` and `clean`: remove generated intermediates.
- Important configuration:
  - `INC_UAPI = ../../../../../include/uapi`.
  - `CPPFLAGS = -D__user=` for preprocessing kernel headers with `ctypesgen`.
  - `all_cfiles.c` is generated by concatenating `#include` lines for all route/device `.c` files.
- Dependencies: `ctypesgen`, `gcc`, Python scripts in the same directory, and the UAPI `linux/comedi.h`.
- Integration role: defines the round-trip workflow C -> Python -> CSV and CSV -> C.
- Risks:
  - `all_cfiles.c` appends with `>>` and does not clear the file first; repeated invocations may duplicate includes unless the file is cleaned.
  - Toolchain assumptions are strong: host must have `ctypesgen`, compatible `gcc`, and Python environment.
  - Generated outputs live in `c/` and `csv/`, so stale artifacts can confuse comparisons if not cleaned.
- Study notes: the repo treats the C tables as generated assets, but this Makefile also supports reverse-extracting them back to editable CSV.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/tools/convert_c_to_py.c`
- Purpose: compile-time extractor that loads the real C route tables and writes a Python file (`ni_values.py`) containing serializable dictionaries.
- Important symbols:
  - Defines `NI_ROUTE_VALUE_EXTERNAL_CONVERSION 1` before including route tables, enabling richer marker inspection.
  - Includes `../ni_route_values.c`, `../ni_device_routes.c`, and generated `all_cfiles.c` to pull the full dataset into one program.
  - `family_write()` emits `ni_route_values = {...}`.
  - `device_write()` emits `ni_device_routes = {...}`.
  - `MARKED_V/I/U` and `UNMARK()` from the header decode tagged register values.
- Dependencies: generated/real route table translation units, standard C library I/O, NI signal metadata from the included headers.
- Integration role: bridge from compiled C data structures to a Python representation used by downstream CSV exporters.
- Risks:
  - Relies on textual inclusion of multiple `.c` files; duplicate symbol issues are avoided only because this is a standalone converter build.
  - Validity checks are limited to signal-range and marker-bit sanity.
  - Output format is Python source, not JSON; downstream scripts must import it successfully.
- Study notes: the “external conversion” mode exists primarily for this tool so it can preserve `V/I/U` distinctions that would otherwise collapse in kernel builds.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/tools/convert_csv_to_c.py`
- Purpose: converts editable CSV route tables back into generated C source, extern headers, and makefile fragments.
- Important symbols/functions:
  - `routedict_to_structinit_single()`: builds a `struct family_route_values` initializer.
  - `routedict_to_routelist_single()`: builds a `struct ni_device_routes` initializer.
  - `DeviceRoutes` and `RouteValues`: `CSVCollection` subclasses that load CSV sheets and emit the corresponding generated files.
  - `c_to_o()`: helper for makefile object-list fragments.
- Configuration/behavior:
  - Uses `eval(..., comedi_h.__dict__)` to numerically sort signal names according to UAPI constants.
  - Emits consolidated files plus per-device/per-family files into `c/`.
  - Generates extern headers `ni_device_routes/all.h` and `ni_route_values/all.h`.
- Dependencies: `comedi_h` Python binding, `CSVCollection`, filesystem layout, and CSV sheets under `csv/route_values` and `csv/device_routes`.
- Integration role: this is the main forward generator from spreadsheet-like route definitions to checked-in C tables.
- Risks:
  - `eval()` on CSV-derived signal expressions is powerful and assumes trusted input.
  - `return_name=True` path in `routedict_to_structinit_single()` returns `N`, which is undefined; currently unused but broken.
  - The generator preserves comments only from templates, not arbitrary manual annotations inside existing generated files.
- Study notes: understanding the source/destination transposition logic is key; CSVs are row-major by source, while the generated tables are destination-major.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/tools/convert_py_to_csv.py`
- Purpose: exports the Pythonized route tables in `ni_values.py` into CSV files for human editing/review.
- Important symbols/functions:
  - `iter_src_values()` passes through `{src: value}` mappings for route-value tables.
  - `iter_src()` treats each listed source as boolean-present for device-route tables.
  - `create_csv()` pivots `dest -> src` data into CSV rows keyed by source.
  - `to_csv()` writes both `csv/route_values/*.csv` and `csv/device_routes/*.csv`.
- Dependencies: `CSVCollection.source_column_name`, `ni_names.value_to_name`, imported generated `ni_values`.
- Integration role: reverse side of the generation loop, letting checked-in C data become editable spreadsheets.
- Risks:
  - Assumes every numeric signal has a reverse name in `value_to_name`.
  - Device-route export discards richer metadata because those tables are boolean only.
  - Existing CSVs are overwritten without merge logic.
- Study notes: together with `convert_c_to_py.c`, this script enables round-tripping from compiled C initializers back to structured CSV.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/tools/csv_collection.py`
- Purpose: lightweight loader for a directory of semicolon-delimited CSV sheets into nested dictionaries.
- Important symbols/configuration:
  - `CSVCollection` subclasses `dict`.
  - `delimiter = ';'`, `quotechar = '"'`, `source_column_name = 'Sources / Destinations'`.
  - Constructor filters out commented rows/columns and optionally strips whitespace.
- Behavior:
  - Each file becomes one top-level entry keyed by basename.
  - Each row becomes `source -> {dest: cell_value}`.
  - Empty/comment-only rows and empty destination maps are dropped.
- Dependencies: Python `csv`, `glob`, `os`.
- Integration role: common parser used by both CSV-to-C generators.
- Risks:
  - Comment handling is simplistic: only first-character checks.
  - Duplicate source names in a CSV would be silently overwritten by dict construction.
  - No schema validation beyond presence of the named source column.
- Study notes: this is intentionally minimal; correctness mostly depends on disciplined CSV input.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/tools/make_blank_csv.py`
- Purpose: emits a template CSV with every known NI signal as both potential source rows and destination columns.
- Important symbols: `to_csv()`, `CSV_DIR = 'csv'`, `value_to_name` ordering from `ni_names`.
- Dependencies: `CSVCollection.source_column_name`, `ni_names.value_to_name`, standard `csv` and `os`.
- Integration role: bootstraps a new family/device table for manual population.
- Risks: writes a single generic `csv/blank_route_table.csv` and overwrites it; no context-specific pruning.
- Study notes: useful for starting a table, but the resulting matrix is maximal and must be curated down.

## `sources/bpf-next/drivers/comedi/drivers/ni_routing/tools/ni_names.py`
- Purpose: builds bidirectional mappings between NI signal numeric values and readable symbolic names from `comedi_h`.
- Important symbols:
  - `ni_macros`: list of parameterized NI naming macros to enumerate (`NI_PFI`, `TRIGGER_LINE`, `NI_RTSI_BRD`, counters, etc.).
  - `get_ni_names()`: constructs `name_to_value` and `value_to_name`.
  - Explicitly seeds non-`NI_` names `PXI_Star` and `PXI_Clk10`.
- Behavior:
  - Enumerates macro instances by calling `f(i)` across the macro-defined range `0 .. f(-1)-f(0)`.
  - Adds static `NI_*` constants within the `NI_COUNTER_NAMES_MAX < v < NI_NAMES_BASE + NI_NUM_NAMES` range.
- Dependencies: imported generated `comedi_h`.
- Integration role: canonical name/value translator for CSV headers, sorting, and human-readable export.
- Risks:
  - Reverse map `value_to_name` will silently collapse aliases if multiple names share one numeric value.
  - Macro-range inference depends on the `f(-1)` convention from `comedi_h`.
- Study notes: this module is why the tooling can sort and label routes using the same numeric ordering the kernel uses.

## `sources/bpf-next/drivers/comedi/drivers/ni_stc.h`
- Purpose: major hardware-definition header for NI DAQ-STC, E-series, 611x/6143, and M-series register programming, plus NI board/private-driver metadata.
- Important symbols/configuration:
  - Hundreds of register offsets and bitfield macros for AI/AO/counter/DIO/RTSI/PFI/PLL/CDIO control, such as `NISTC_AI_MODE1_CONVERT_SRC(x)`, `NISTC_RTSI_TRIG_DIR_SUB_SEL1`, `NI_M_PFI_OUT_SEL_REG(x)`, `NI_M_PLL_CTRL_*`.
  - Family-specific register regions for PCI E-series, 611x, 6143, and M-series.
  - Enums: `ai_gain_*`, `caldac_enum`, `ni_reg_type`.
  - `struct ni_board_struct`: board capabilities and calibration metadata.
  - `struct ni_private`: driver state, soft copies of hardware routing registers, DMA channels/rings, calibration storage, board-family flags, and `struct ni_route_tables routing_tables`.
- Dependencies: `ni_tio.h`, `ni_routes.h`, kernel types/macros like `BIT`, `spinlock_t`.
- Integration role:
  - This is the hardware-programming substrate beneath the abstract route tables.
  - Route/value tables ultimately correspond to selector fields defined here, especially RTSI/PFI mux fields and AI/AO/counter source selectors.
  - `ni_private` shows where route-management state is cached in the driver.
- Risks:
  - Huge surface area with cross-family overloads; the same conceptual route may use different selectors/registers per family.
  - Comments explicitly document undocumented or ambiguous RTSI direction semantics.
  - Soft-copy fields in `ni_private` imply careful synchronization requirements when multiple subsystems touch routing state.
- Study notes: if the route-table files say what is legal and what numeric selector to use, `ni_stc.h` says where that selector is written and what extra control bits/direction state accompany it.
