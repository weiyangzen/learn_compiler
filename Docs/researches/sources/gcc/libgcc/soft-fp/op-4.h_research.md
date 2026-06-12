# Research: sources/gcc/libgcc/soft-fp/op-4.h

## Purpose
Provides the four-word fraction backend used when a floating format’s working fraction is too large for one or two soft-fp words. In this subset it is especially important for quad precision on 32-bit-word hosts.

## Important APIs/data structures
Important macros include `_FP_FRAC_DECL_4`, `_FP_FRAC_COPY_4`, `_FP_FRAC_SLL_4`, `_FP_FRAC_SRL_4`, `_FP_FRAC_SRST_4`, `_FP_FRAC_SRS_4`, `_FP_FRAC_ADD_4`, `_FP_FRAC_SUB_4`, `_FP_FRAC_ADDI_4`, `_FP_FRAC_CLZ_4`, `_FP_UNPACK_RAW_4`, and `_FP_PACK_RAW_4`. The multiplication section builds larger temporaries by combining four-word inputs into eight-word intermediates.

## Control flow
Most helpers are explicit loops over the four-word arrays. Left and right shifts compute both whole-word skips and intra-word shift distances, then propagate bits across array elements. Sticky-right-shift logic tracks any discarded nonzero words or partial-word residue before OR-ing a sticky bit into the low word. Addition, subtraction, and multiplication are delegated to helper macros that operate on explicit word lists.

## Dependencies
Relies on `_FP_W_TYPE`, `_FP_I_TYPE`, `_FP_W_TYPE_SIZE`, `__FP_CLZ`, and several helper macros such as `__FP_FRAC_ADD_4`, `__FP_FRAC_SUB_4`, `__FP_FRAC_ADDI_4`, and the eight-word interfaces from `op-8.h`. The raw pack/unpack helpers also require a format-specific union with `frac0..frac3` fields.

## Integration points
This header is included through `soft-fp.h` and is selected by `quad.h` when `_FP_W_TYPE_SIZE < 64`. Any quad-precision wrapper in this subset that uses `FP_DECL_Q` on a 32-bit-word host will eventually rely on these four-word primitives.

## Risks
The loop-heavy shift logic is subtle, and the in-source comment marking `_FP_FRAC_SRL_4` as having been broken before is an explicit warning that this area is bug-prone. Performance can also vary significantly by target because many operations are expanded inline over arrays of words.

## Test/build signals
The presence of both four-word raw pack/unpack helpers and eight-word multiplication intermediates shows that this backend is intended for very wide formats rather than generic use. Successful compilation depends on the surrounding environment defining the helper arithmetic macros that this header only names.
