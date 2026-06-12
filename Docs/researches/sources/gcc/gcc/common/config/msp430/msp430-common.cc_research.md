# Research: sources/gcc/gcc/common/config/msp430/msp430-common.cc

**Purpose**  
Handles generic `-mmcu=` aliases for MSP430 in the shared option layer so older spellings map to baseline CPU families before backend-specific validation.

**Important APIs/Data Structures**  
`msp430_handle_option` watches `OPT_mmcu_` and recognizes `msp430`, `msp430x`, and `msp430xv2` case-insensitively. It updates global `target_cpu` and clears `target_mcu` so later code can emit special predefined macros for these generic names.

**Control Flow**  
The handler only inspects `-mmcu=`. Matching generic names rewrites shared global state; all other values fall through so the backend can perform fuller validation.

**Dependencies**  
Uses `strcasecmp`, target globals `target_cpu` and `target_mcu`, MSP430 CPU enum values, and standard GCC option decoding types.

**Integration Points**  
This is an early normalization step before backend MCU processing and preprocessor define emission. It is exported through `TARGET_HANDLE_OPTION`.

**Risks**  
Because it mutates globals instead of the passed option structs, the code depends on MSP430's broader option model. The generic aliases are intentionally special-cased, so future MCU naming changes must preserve this compatibility path.

**Test/Build Signals**  
Expected signals are option parsing tests for the generic `-mmcu=` names and preprocessor-output checks for the resulting baseline CPU defines.
