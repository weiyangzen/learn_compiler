# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/main.h

Source group: `group-002773-8c694b8dbd75`
Grouped report: `Docs/researches/groups/group-002773-8c694b8dbd75_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/main.h`
Purpose: small public header for `main.c` exports and driver-wide helpers used by other b43 compilation units.

Important symbols/configuration:
- `b43_modparam_verbose` and `enum b43_verbosity` define logging levels and the build-dependent default (`DEBUG` builds default to debug verbosity, otherwise info).
- `PAD_BYTES` helpers are structure-padding macros for layout-sensitive structs elsewhere.
- Inline rate classifiers `b43_is_cck_rate` / `b43_is_ofdm_rate` are used to branch PHY/MAC programming.
- Declares exported control helpers: SHM/hostflags/TSF accessors, dummy transmission, core reset, controller restart, power-save bit flags, MAC suspend/enable/clock/frequency helpers, and firmware request/release helpers.

Dependencies/integration:
- Includes `b43.h` for core types/constants.
- Serves as the interface boundary from the central driver logic into PHY/common code and other subsystems that need reset, SHM, TSF, or firmware APIs.

Risks:
- This header exposes low-level routines with strong state assumptions not encoded in the signatures; callers must already know locking and device-state requirements.
- Power-save flags are bitwise and mutually constrained; misuse is only guarded by runtime warnings in `main.c`.

Study notes:
- Treat this file as the minimal API surface of `main.c`; if another file touches MAC/TSF/firmware state, it likely comes through one of these declarations.
