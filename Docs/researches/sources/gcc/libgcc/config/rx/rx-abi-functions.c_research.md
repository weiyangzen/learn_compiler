# Research: sources/gcc/libgcc/config/rx/rx-abi-functions.c

## Purpose
Supplies RX ABI helper entrypoints that libgcc does not export directly under the RX-mandated names. It wraps libgcc comparison/conversion helpers and fills in ABI-specific 64-bit comparison routines.

## Important APIs/Data Structures
- Functions: _COM_CMPLTd, _COM_CMPGTd, _COM_CMPLEd, _COM_CMPGEd, _COM_CMPEQd, _COM_CMPNEd, _COM_CONVfd, _COM_CONVdf, _COM_CONVd64s, _COM_CONVd64u, _COM_CMPLTf, _COM_CMPGTf, _COM_CMPLEf, _COM_CMPGEf, _COM_CMPEQf, _COM_CMPNEf, and 12 more.
- External helper dependencies declared here: __ltdf2, __gtdf2, __ledf2, __gedf2, __eqdf2, __nedf2, __ltsf2, __gtsf2, __lesf2, __gesf2, __eqsf2, __nesf2, __cmpdi2, __ucmpdi2.

## Control Flow
Most entrypoints are direct wrappers: they call the matching libgcc comparison helper and convert libgcc's tri-state result into the RX ABI boolean convention, or rely on C casts for scalar conversions. Conditional compilation selects either 64-bit-double aliases or 32-bit-double emulation helpers.

## Dependencies
- External symbols/helpers: __ltdf2, __gtdf2, __ledf2, __gedf2, __eqdf2, __nedf2, __ltsf2, __gtsf2, __lesf2, __gesf2, __eqsf2, __nesf2, __cmpdi2, __ucmpdi2.
- Depends on libgcc comparison helpers such as `__ltdf2`, `__cmpdi2`, and `__ucmpdi2`, which are built elsewhere in libgcc.

## Integration Points
- Exposes libgcc/runtime entrypoints such as _COM_CMPLTd, _COM_CMPGTd, _COM_CMPLEd, _COM_CMPGEd, _COM_CMPEQd, _COM_CMPNEd, _COM_CONVfd, _COM_CONVdf, and 20 more for compiler-emitted calls or runtime startup hooks.

## Risks
- ABI alias mismatches would surface as link-time or, worse, silent runtime incompatibilities with compiler-generated RX support calls.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
