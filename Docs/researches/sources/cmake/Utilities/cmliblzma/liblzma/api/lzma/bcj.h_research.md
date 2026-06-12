# Research: sources/cmake/Utilities/cmliblzma/liblzma/api/lzma/bcj.h

## Purpose
This header declares the branch/call/jump conversion filters used to preprocess executable code before compression. These filters normalize relative addresses in machine code so later compression stages see more repetitive byte patterns.

## Important APIs/data structures
The file mainly exports filter IDs for `lzma_filter.id`: `LZMA_FILTER_X86`, `LZMA_FILTER_POWERPC`, `LZMA_FILTER_IA64`, `LZMA_FILTER_ARM`, `LZMA_FILTER_ARMTHUMB`, `LZMA_FILTER_SPARC`, `LZMA_FILTER_ARM64`, and `LZMA_FILTER_RISCV`. The only options struct is `lzma_options_bcj`, currently containing `start_offset`.

## Control flow
There is no executable logic here. The control model is declarative: callers place one of these IDs in a filter chain and optionally provide `lzma_options_bcj`. The documentation emphasizes that BCJ filters do not change data size and that encode/decode must use matching non-default options.

## Dependencies
The header depends on `LZMA_H_INTERNAL`, `lzma_vli` constants from `vli.h`, and the generic filter-chain model from `filter.h`.

## Integration points
These IDs are consumed through `lzma_filter` arrays in `filter.h`, `block.h`, and `container.h`. They are especially relevant when pairing architecture-specific preprocessing with `LZMA_FILTER_LZMA2` from `lzma12.h`.

## Risks
The main compatibility risk is mismatched `start_offset` between encoder and decoder for non-default use cases. Another explicit limitation is that BCJ filters currently do not support `LZMA_SYNC_FLUSH`; using that action can surface `LZMA_OPTIONS_ERROR`.

## Test/build signals
Important signals are round-trip tests for each filter ID and flush-mode rejection behavior. Because the file is only declarations and documentation, correctness depends on other modules honoring these IDs and option semantics consistently.
