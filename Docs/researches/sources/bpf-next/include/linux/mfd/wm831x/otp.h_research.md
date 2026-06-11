# Research: sources/bpf-next/include/linux/mfd/wm831x/otp.h

Source group: `group-003782-607965c07fc6`
Grouped report: `Docs/researches/groups/group-003782-607965c07fc6_research.md`

## `sources/bpf-next/include/linux/mfd/wm831x/otp.h`
- Purpose: public OTP/fuse interface declarations and register-field definitions for WM831x unique ID and factory/customer OTP regions.
- Important symbols: lifecycle hooks `wm831x_otp_init()` and `wm831x_otp_exit()`; eight consecutive unique-ID register fields; factory/customer OTP ID fields such as `WM831X_OTP_FACT_FINAL`, `WM831X_OTP_CUST_FINAL`, and `WM831X_OTP_AUTO_PROG`.
- Important configuration: factory OTP registers encode analogue trims (`DC1/2/3_TRIM`, `OSC_TRIM`, `BG_TRIM`, `LPBG_TRIM`), child I2C address data, charge trim, and chip ID; `DBE CHECK DATA` exposes a validity/data field for OTP verification.
- Dependencies/integration: depends on a forward-declared `struct wm831x`; likely consumed by the WM831x core and any code needing silicon identity, trim data, or OTP programming state.
- Risks: the repeated macro names `WM831X_UNIQUE_ID_MASK/SHIFT/WIDTH` are reused for multiple registers, so the header only preserves field geometry, not register identity; code must pair these macros with the correct register address externally.
- Study notes: this file is mostly about fuse layout rather than access mechanics; the presence of `*_FINAL` and `OTP_AUTO_PROG` suggests one-way programming state is important, but actual write sequencing is not visible here.
