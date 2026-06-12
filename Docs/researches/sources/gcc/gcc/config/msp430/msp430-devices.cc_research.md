# Research: sources/gcc/gcc/config/msp430/msp430-devices.cc

## Purpose
Implements MSP430 MCU metadata discovery. It finds `devices.csv`, parses per-device ISA and hardware-multiplier attributes, falls back to a compiled-in device table when needed, and exposes the resulting metadata through the global `extracted_mcu_data`.

## Important APIs/data structures
- Global state:
  - `struct t_msp430_mcu_data extracted_mcu_data`
  - `char *derived_devices_csv_loc`
  - `hard_msp430_mcu_data[605]`
- Path helpers:
  - `canonicalize_path_dirsep`
  - `msp430_dirname`
  - `extract_devices_dir_from_exec_prefix`
  - `extract_devices_dir_from_collect_gcc`
- Discovery/parsing entry points:
  - `msp430_check_env_var_for_devices`
  - `msp430_check_path_for_devices`
  - `msp430_extract_mcu_data`
- Internal parsers:
  - `parse_devices_csv_1`
  - `parse_devices_csv`

## Control flow
- Path discovery has three layers:
  1. `msp430_check_path_for_devices` scans `-I`/`-L` paths passed via driver specs and, on success, returns a synthesized `-mdevices-csv-loc=...` option.
  2. `msp430_check_env_var_for_devices` searches `MSP430_GCC_INCLUDE_DIR`, `GCC_EXEC_PREFIX`, and `COLLECT_GCC`, transforming the latter two into the installed `.../msp430-elf/include/devices/devices.csv` path.
  3. `parse_devices_csv` prefers explicit `msp430_devices_csv_loc`, then `derived_devices_csv_loc`, then environment discovery.
- `parse_devices_csv_1` reads the CSV line by line. It first locates the heading row beginning with `# Device Name`, records the column indexes for `CPU_TYPE` and `MPY_TYPE`, then scans data rows for an MCU-name match. It validates column presence, validates each parsed value against expected one-character encodings, and populates `extracted_mcu_data`.
- `msp430_extract_mcu_data` is a one-shot loader guarded by a static `executed` flag. It tries CSV-based lookup first, distinguishes “MCU not found” from “CSV not found”, then falls back to a reverse scan of `hard_msp430_mcu_data`. After loading, it validates the encoded `hwmpy` and `revision` values and emits warnings only in selected cases.

## Dependencies
- Includes GCC backend, diagnostics, i18n, and language-hook headers plus `msp430-devices.h`.
- Reads driver/compiler globals such as `msp430_warn_devices_csv`, `msp430_warn_mcu`, and `msp430_devices_csv_loc`.
- Uses GCC allocation and utility helpers such as `xstrdup`, `concat`, `ARRAY_SIZE`, and warning/error facilities.

## Integration points
- Driver spec functions in `driver-msp430.cc` call the path and MCU-extraction routines.
- `msp430.cc` calls `msp430_extract_mcu_data` to derive ISA, warnings, and hwmult behavior from `-mmcu`.
- The compiled-in `hard_msp430_mcu_data` table is effectively a fallback database that keeps the port functional without an external CSV.

## Risks
- `msp430_extract_mcu_data` only executes once per process. That matches normal single-target invocation, but it means later calls with a different MCU name are ignored.
- CSV parsing is intentionally format-specific and fragile to schema drift; the heading row must begin exactly with `# Device Name`, and encoded values are restricted to narrow one-character sets.
- The fallback table is large and manually synchronized with external TI data; stale entries can silently skew ISA or library selection.
- Path discovery mutates allocated strings and assumes installation layouts closely resemble GCC defaults.

## Test/build signals
- Driver/compiler integration tests should verify all three discovery modes: explicit `-mdevices-csv-loc`, `-I`/`-L` search, and environment-based discovery.
- Negative tests should cover missing headings, invalid `CPU_TYPE`/`MPY_TYPE`, unknown MCUs, and absent `devices.csv`.
- Functional tests should confirm CSV data overrides the hard-coded table when present and that `revision`/`hwmpy` feed later `-mcpu` and hwmult decisions correctly.
