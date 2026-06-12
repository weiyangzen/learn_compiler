# Research: sources/gcc/gcc/config/msp430/msp430-devices.h

## Purpose
Declares the MCU metadata structure and helper APIs used by both the MSP430 driver and compiler proper to interpret `-mmcu` and locate device-support files.

## Important APIs/data structures
- `struct t_msp430_mcu_data`
  - `name`
  - `revision` with encoded ISA generations `0/1/2`
  - `hwmpy` with encoded hardware-multiply capabilities `0/1/2/4/8`
- Global state: `extern struct t_msp430_mcu_data extracted_mcu_data`.
- Helpers: `msp430_extract_mcu_data`, `msp430_check_env_var_for_devices`, `msp430_dirname`.

## Control flow
- No executable logic is defined here. The file defines the data contract that other translation units follow.
- The comments encode validation rules that downstream code uses when parsing `devices.csv` and fallback tables.

## Dependencies
- Assumes consumers share the same numeric meanings for `revision` and `hwmpy`.
- Implementations live in `msp430-devices.cc`.

## Integration points
- Included by `driver-msp430.cc` and backend sources that need MCU-derived ISA/hwmult facts.
- Serves as the cross-phase ABI between driver spec functions and compiler target hooks.

## Risks
- The encoded integer fields are compact but brittle; adding new CPU or multiplier families requires synchronized updates across parsers, warnings, and library selection logic.
- `extracted_mcu_data` is global mutable state, so ordering and one-time initialization behavior matter.

## Test/build signals
- Compilation tests should confirm all consumers agree on the struct layout and declarations.
- Functional tests should validate that parsed MCU metadata drives identical decisions in the driver and compiler proper.
