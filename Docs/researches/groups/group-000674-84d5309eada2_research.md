## `sources/binutils-gdb/zlib/zlib.h`
Purpose: public API and ABI contract for zlib 1.3.1. It defines the stream model, gzip file interface, checksums, feature macros, version checks, and compatibility macros used by all callers.

- Important symbols:
  `ZLIB_VERSION`/`ZLIB_VERNUM`; `z_stream` and `gz_header`; status/flush/strategy constants such as `Z_OK`, `Z_STREAM_END`, `Z_FINISH`, `Z_DEFAULT_COMPRESSION`; allocator hooks `alloc_func`/`free_func`; opaque gzip handle `gzFile`.
- Dependencies:
  Includes `zconf.h` for platform types/macros like `Bytef`, `uLong`, `ZEXTERN`, `ZEXPORT`, `z_off_t`, `z_size_t`, `FAR`, and large-file controls.
- Integration role:
  This is the sole intended application-facing header. Internal code must match its struct layout, version macros, and exported function signatures. The `deflateInit*`/`inflateInit*` macros route through underscored entry points with version and `sizeof(z_stream)` checks, making header/library mismatch detection part of the ABI.
- ABI/binary-tooling relevance:
  Exported names, calling conventions, struct field order, and macro-based symbol renaming (`Z_PREFIX_SET`, `Z_WANT64`, `Z_LARGE64`) are ABI-sensitive. `struct gzFile_s` is partially exposed only to support the `gzgetc` macro, so even “semi-opaque” layout details matter for binary compatibility.
- Risks:
  Heavy macro indirection can change bound symbols at compile time; misuse of `z_stream` fields or custom allocators can corrupt state; large-file aliasing can silently redirect `gzopen`/`gzseek`/`gztell`; some APIs are explicitly undocumented or compatibility-only.
- Study notes:
  Read this header as the zlib capability map: streaming deflate/inflate, dictionary support, gzip stdio-like wrappers, checksum utilities, and symbol/version compatibility shims.

## `sources/binutils-gdb/zlib/zlib.map`
Purpose: ELF linker version script for shared-library symbol versioning.

- Important symbols/configuration:
  Version nodes progress from `ZLIB_1.2.0` through `ZLIB_1.2.12`. Each node exports newly added APIs such as `deflatePrime`, `inflateReset2`, `gzbuffer`, `uncompress2`, `gzfread`, `crc32_combine_gen`, and inherits prior nodes.
- Dependencies:
  Must stay aligned with the declarations and implementations in `zlib.h`/source files. It also marks many implementation symbols local, including helpers like `inflate_fast`, `inflate_table`, `zcalloc`, `zcfree`, and `z_errmsg`.
- Integration role:
  Controls which symbols are externally visible from the shared zlib and which historical version tag they carry. This preserves backward compatibility for dynamically linked consumers.
- ABI/binary-tooling relevance:
  Directly affects `ld`/`objdump`/runtime symbol resolution. Adding, removing, or moving a symbol between version nodes is an ABI change even if the C prototype is unchanged.
- Risks:
  Header/source/map drift can produce missing exports or accidental public symbols. The local wildcard `_ *` is broad and could hide or expose unintended names depending on toolchain/symbol naming.
- Study notes:
  Useful for reconstructing API evolution: each block roughly documents when a public function became part of the shared-library ABI.

## `sources/binutils-gdb/zlib/zlib.pc.in`
Purpose: pkg-config template for consumers building against zlib.

- Important configuration:
  Substituted variables `@prefix@`, `@libdir@`, `@sharedlibdir@`, `@includedir@`, `@VERSION@`; emitted metadata `Name`, `Description`, `Version`, `Libs`, and `Cflags`.
- Dependencies:
  Filled by the build/install system; consumers use `pkg-config --cflags --libs zlib`.
- Integration role:
  Provides a canonical way for downstream builds to find headers and both regular/shared library directories via `-L${libdir} -L${sharedlibdir} -lz`.
- Risks:
  Dual `-L` entries can affect library search order; incorrect substitution paths would misdirect consumers at link time.
- Study notes:
  Minimal packaging metadata only; no transitive `Requires` are declared.

## `sources/binutils-gdb/zlib/zutil.c`
Purpose: target-dependent utility implementation backing the zlib core.

- Important symbols:
  `z_errmsg` error-string table; `zlibVersion()`; `zlibCompileFlags()` bitfield encoder; `zError()`; fallback memory routines `zmemcpy`, `zmemcmp`, `zmemzero`; default/internal allocators `zcalloc` and `zcfree`; debug-only `z_error`.
- Dependencies:
  Includes `zutil.h`; includes `gzguts.h` unless `Z_SOLO`; behavior is controlled by many compile-time macros such as `ZLIB_DEBUG`, `HAVE_MEMCPY`, `SYS16BIT`, `__TURBOC__`, `M_I86`, `NO_GZIP`, `FASTEST`.
- Integration role:
  Supplies shared runtime utilities used across compression, decompression, gzip wrappers, and diagnostics. `zlibCompileFlags()` is paired with the bit definitions documented in `zlib.h`.
- ABI/binary-tooling relevance:
  `zlibVersion`, `zlibCompileFlags`, and `zError` are exported API. `zcalloc`/`zcfree` are internal by intent but appear in the version script’s local section, showing they must exist yet remain hidden.
- Risks:
  The 16-bit DOS allocation paths use pointer normalization and a global table with no concurrency protection; fallback allocator multiplies `items * size` without visible overflow checks; compile-flag reporting depends on preprocessor state and can diverge from expectations if build flags change.
- Study notes:
  This file is mostly portability scaffolding rather than compression logic. The historical 16-bit branches show how much of zlib’s design is shaped by long-term ABI and platform support.

## `sources/binutils-gdb/zlib/zutil.h`
Purpose: internal zlib configuration header for shared constants, portability glue, memory helpers, and debug macros.

- Important symbols/configuration:
  `ZLIB_INTERNAL` hidden-visibility marker; typedefs `uch`, `ush`, `ulg`; `z_errmsg`/`ERR_MSG`/`ERR_RETURN`; defaults `DEF_WBITS`, `DEF_MEM_LEVEL`; block/match constants `STORED_BLOCK`, `STATIC_TREES`, `DYN_TREES`, `MIN_MATCH`, `MAX_MATCH`; allocator macros `ZALLOC`, `ZFREE`, `TRY_FREE`; `ZSWAP32`.
- Dependencies:
  Includes `zlib.h`, then standard headers conditionally; platform branches define `OS_CODE`, `F_OPEN`, and memory-function selection.
- Integration role:
  Centralizes internal compile-time policy for all zlib implementation files. It is explicitly not for applications, which isolates internal helper API from public ABI.
- ABI/binary-tooling relevance:
  Hidden visibility support (`HAVE_HIDDEN`) reduces accidental symbol export. The prototypes for 64-bit combine functions are provided even without large-file support to stabilize internal compilation and some external call sites.
- Risks:
  Platform-condition maze can subtly alter behavior across builds; `NO_MEMCPY`/`HAVE_MEMCPY` selection changes whether libc or local memory routines are used; internal macros like `ERR_RETURN` assume a valid stream state.
- Study notes:
  This is the key header for understanding zlib’s portability model: public types come from `zlib.h`, while implementation defaults and platform specialization live here.

## `sources/bpf-next/.clippy.toml`
Purpose: Rust Clippy policy for the `bpf-next` tree.

- Important configuration:
  `msrv = "1.85.0"` sets the minimum supported Rust version for lint interpretation; `check-private-items = true` extends linting to non-public code.
- Important restrictions:
  Disallows `kernel::dbg` as a debugging macro analogue; disallows `core::ffi::CStr::as_ptr` and `from_ptr`, steering code to `kernel::prelude::CStrExt::{as_char_ptr,from_char_ptr}` because kernel `char` is always unsigned.
- Dependencies:
  Assumes a kernel Rust environment with `kernel::dbg` and `kernel::prelude::CStrExt`.
- Integration role:
  Encodes project-specific correctness/style constraints that standard Clippy cannot fully express for kernel Rust.
- Risks:
  MSRV and lint policy can break contributor tooling if their Rust/Clippy is older; the C string method bans reflect ABI correctness, so bypassing them risks signedness bugs at FFI boundaries.
- Study notes:
  The file is short but high-signal: it documents that this tree treats kernel/userland `char` semantics as materially different in Rust FFI.

## `sources/bpf-next/.rustfmt.toml`
Purpose: Rust formatting policy for the `bpf-next` tree.

- Important configuration:
  `edition = "2021"` and `newline_style = "Unix"`.
- Dependencies:
  Consumed by `rustfmt`; commented entries are unstable options the project may trial manually later.
- Integration role:
  Keeps formatting consistent with the Rust 2021 edition and Unix line endings across the tree.
- Risks:
  Commented unstable options are intentionally not active; enabling them in one environment but not another would create formatting churn.
- Study notes:
  This file is intentionally conservative: only stable, low-surprise formatting knobs are enforced.

## `sources/bpf-next/Kbuild`
Purpose: top-level kernel build orchestration for generated headers, sanity checks, and directory descent.

- Important symbols/configuration:
  Generated artifacts include `include/generated/bounds.h`, `timeconst.h`, `asm-offsets.h`, and `rq-offsets.h`; phony target `prepare`; syscall check target `missing-syscalls`; header integrity check target set `atomic-checks`.
- Dependencies:
  Uses kernel build macros like `filechk`, `if_changed`, `if_changed_dep`; depends on generated assembly files from `kernel/`, `arch/$(SRCARCH)/`, and `scripts/checksyscalls.sh`; requires `bc`, shell, compiler, and optionally `sha1sum`.
- Integration role:
  This is the pre-recursion build spine. It ensures architecture/time/scheduler offsets and syscall/header sanity are established before descending into major subsystems via `obj-y` and config-gated `obj-$(CONFIG_...)`.
- Risks:
  Tool availability matters: missing `sha1sum` downgrades an atomic-header integrity check to a warning; generated-header ordering is strict, so dependency mistakes would poison later compilation.
- Study notes:
  The file shows the kernel’s two-layer build pattern: first generate global derived headers/checks, then recurse into subsystem directories selected by architecture and config.

## `sources/bpf-next/Kconfig`
Purpose: top-level kernel configuration menu definition.

- Important configuration:
  Sets `mainmenu "Linux/$(ARCH) $(KERNELVERSION) Kernel Configuration"` and sources the major subsystem Kconfig trees in order.
- Dependencies:
  Pulls in `scripts/Kconfig.include`, then `init`, `kernel`, `fs`, `mm`, `net`, `drivers`, `security`, `crypto`, `lib`, `Documentation`, and `io_uring` Kconfig files.
- Integration role:
  Acts as the root of the kernel configuration graph. It does not define options itself here; it composes subsystem menus into the complete configurator view.
- Risks:
  Ordering matters for visibility, defaults, and dependency resolution across sourced Kconfig fragments; missing or moved source paths would break configuration traversal.
- Study notes:
  This file is the entry point for understanding feature configuration scope, but the actual option definitions live in the sourced subsystem files, not here.
