# Research: sources/gcc/libgcc/unwind-dw2-fde-dip.c

## Purpose
This file augments DWARF FDE lookup with dynamic-loader awareness. It finds FDEs in loaded DSOs by scanning `PT_GNU_EH_FRAME`/equivalent program headers and consulting `.eh_frame_hdr`, avoiding mandatory register/deregister callbacks for shared objects.

## Important APIs/Data Structures
- Reuses the registered-frame implementation by temporarily redefining `_Unwind_Find_FDE` and including `unwind-dw2-fde.c`.
- `struct unw_eh_callback_data`, `struct unw_eh_frame_hdr`, and `frame_hdr_cache_element` hold dynamic-loader search state and the small header cache.
- Key functions are `_Unwind_IteratePhdrCallback`, `find_fde_tail`, and the public `_Unwind_Find_FDE`.

## Control Flow
- `_Unwind_Find_FDE` first checks the registered-frame path (`_Unwind_Find_registered_FDE`).
- If not found, it prefers `_dl_find_object` when available; otherwise it calls `dl_iterate_phdr` with `_Unwind_IteratePhdrCallback`.
- The callback identifies the loaded segment containing the PC, locates the matching EH frame header and dynamic section, and updates an LRU-ish cache keyed by PC range plus loader add/sub counters.
- `find_fde_tail` parses the `.eh_frame_hdr`, uses the binary-search table when available, and falls back to `linear_search_fdes` over the underlying `.eh_frame` stream otherwise.

## Dependencies
- Requires ELF and dynamic-loader interfaces (`elf.h`, `link.h`, `dl_iterate_phdr`, optionally `_dl_find_object`).
- Reuses pointer-decoding helpers from `unwind-pe.h` and FDE logic from `unwind-dw2-fde.c`.

## Integration Points
- This is the dynamic-image complement to manual registration.
- It feeds `struct dwarf_eh_bases` back to `unwind-dw2.c`, which then decodes the matching CIE/FDE for actual unwinding.

## Risks
- Behavior is highly platform-conditional; many `USE_PT_GNU_EH_FRAME` branches exist for libc/OS combinations.
- Cache correctness depends on loader counters and PC-range assumptions.
- Fallback linear scans are slower and rely on correct decoding of potentially mixed-encoding FDE streams.

## Test/Build Signals
- Build relevance depends on `HAVE_LD_EH_FRAME_HDR`, `TARGET_DL_ITERATE_PHDR`, and OS/libc macros.
- A strong validation signal is successful unwinding through shared libraries without explicit `__register_frame*` calls.
