# Research: sources/gcc/gcc/common/config/nvptx/nvptx-common.cc

**Purpose**  
Defines NVPTX common hooks for unwind selection, named-section support, and default ABI mode.

**Important APIs/Data Structures**  
`nvptx_except_unwind_info` always returns `UI_TARGET`, delegating unwind semantics to target-specific handling. The file disables named sections with `TARGET_HAVE_NAMED_SECTIONS false` and sets `TARGET_DEFAULT_TARGET_FLAGS` to `MASK_ABI64`.

**Control Flow**  
Only `nvptx_except_unwind_info` has runtime behavior, and it is a constant return path. Everything else is hook configuration captured in `targetm_common`.

**Dependencies**  
Includes `memmodel.h` and `tm_p.h` in addition to the common-target headers because unwind support is target-defined. Uses option and flag infrastructure from GCC common code.

**Integration Points**  
Generic code consults this file to learn that NVPTX uses target-defined unwind information and does not support named sections in the common-target sense.

**Risks**  
This file is compact but semantically strong: forcing ABI64 and disabling named sections affects broad toolchain assumptions. If binutils or runtime support changes, these defaults may need coordinated updates.

**Test/Build Signals**  
Signals come from NVPTX compilation and runtime tests that exercise unwind metadata, section emission, and 64-bit ABI defaults.
