# Research: sources/gcc/gcc/common/config/avr/avr-common.cc

## Purpose
This file defines AVR's common target-hook defaults for optimization tuning, floating-point configuration defaults, and validation of `-mdouble=` and `-mlong-double=` against configure-time support.

## Important APIs/Data Structures
The main APIs are `avr_option_optimization_table` and `avr_handle_option`. The option table disables several transforms considered harmful or wasteful for AVR, such as tree switch conversion, caller-saves, and CRC optimization, while also setting AVR-specific fuse and data-race defaults.

## Control Flow
The optimization table encodes most behavior. The explicit option hook only handles floating-type width options: it validates whether the requested double or long-double width was enabled at configure time, updates paired AVR option fields to keep double and long double consistent when required, and treats unsupported requests as hard errors.

## Dependencies
The file depends on compile-time configuration macros like `WITH_DOUBLE64`, `HAVE_DOUBLE32`, `HAVE_LONG_DOUBLE64`, and `HAVE_LONG_DOUBLE_IS_DOUBLE`, plus GCC diagnostics and option decoding.

## Integration Points
These defaults feed the shared GCC option pipeline via `targetm_common`. The comments explicitly tie the validation logic to the driver's `driver-avr.cc:avr_double_lib()` behavior so compile-time and driver-time decisions stay aligned.

## Risks
The main risk is divergence between configure-time library availability, driver specs, and this hook's validation logic. Because AVR relies on aggressive local default tuning, changing optimization defaults here can have code-size and code-generation consequences quickly.

## Test/Build Signals
Signals include correct diagnostics for unsupported `-mdouble=` and `-mlong-double=` combinations, expected optimization defaults in AVR option tests, and successful builds under each configured floating-width combination.
