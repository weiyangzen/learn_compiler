# Research: sources/gcc/libatomic/fsub_n.c
## Purpose
- Specializes the shared fetch-operation template for subtraction on sized atomic objects.

## Important APIs/Data Structures
- Defines `NAME sub` and `OP(X,Y) ((X) - (Y))` before including `fop_n.c`.
- Generates both `fetch_sub` and `sub_fetch` implementations through the template.

## Control Flow
- Delegates its entire runtime behavior to the generic `fop_n.c` fallback chain.
- The only local specialization is the arithmetic operator used to compute the updated value.

## Dependencies
- Depends on `fop_n.c`, `libatomic_i.h`, and the configure-generated capability macros for fetch ops and CAS.

## Integration Points
- Supplies the subtraction portion of libatomic's sized read-modify-write ABI.

## Risks
- Uses the unsigned internal operation type, so behavior is modulo arithmetic; that matches the library's low-level implementation model but can surprise readers expecting signed semantics.
- Any template bug in return-value selection would affect both `fetch_sub` and `sub_fetch`.

## Test/Build Signals
- Exercised by the subtraction sections in `atomic-op-[1-5].c`.
