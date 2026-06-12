# Chunk Research: chunk_3a63ed47484f_0007

Source path: `sources/newlib-cygwin/newlib/Makefile.in`
Line range: 19172-20759

## Scope

This chunk is a generated Automake section from Newlib's top-level `newlib/Makefile.in`. It consists almost entirely of explicit object build rules for archive-member objects in `libc.a` and `libm.a`, plus the generic `.c.o` and `.c.obj` suffix rules. The range begins inside the recipe for `libc/machine/necv70/libc_a-setjmp.o` and ends inside the recipe for `libc/stdlib/libc_a-__ten_mu.o`, so both boundaries depend on neighboring chunks for complete rule pairs.

The visible rules compile machine-specific assembly (`.S`) for many `libc/machine/*` targets, machine-specific math assembly for `libm/machine/*`, and C sources from `libc/argz` and the beginning of `libc/stdlib`. Every explicit source rule has separate Unix object (`.o`) and Windows/Cygwin object (`.obj`) targets.

## APIs And Build Targets

The chunk defines Makefile build targets rather than C APIs. Its exported surface is the set of make rules that other aggregate archive rules can depend on when constructing Newlib libraries.

Visible `libc/machine` assembly rule groups include:

- `necv70/setjmp` continuation from the previous chunk.
- `or1k`, `powerpc`, `rl78`, `sparc`, `tic4x`, `tic6x`, `tic80`, `v850`, `visium`, `xc16x`, and `xstormy16` `setjmp` assembly rules.
- `riscv` rules for `memmove-asm`, `memset`, `memcpy-asm`, `strcmp`, and `setjmp`.
- `rx` rules for `setjmp`, string operations, and memory operations: `strncmp`, `strcmp`, `strncpy`, `strcpy`, `strlen`, `strcat`, `strncat`, `memset`, `mempcpy`, `memcpy`, `memmove`, and `memchr`.
- `sh` rules for `memcpy`, `memset`, `setjmp`, `strcpy`, `strlen`, `strcmp`, and `strncpy`.
- `spu` rules for `setjmp`, printf/scanf wrapper assembly variants, `stack_reg_va`, `spu_timer_flih`, and `spu-mcount`.
- `w65` helper arithmetic and shift rules: `udivhi3`, `umodhi3`, `smulhi3`, `lshrhi`, and `sdivhi3`.
- `x86_64` rules for `setjmp`, `memcpy`, and `memset`.
- `xtensa` rules for `memcpy`, `memset`, `setjmp`, `strcmp`, `strcpy`, `strlen`, and `strncpy`.
- `z8k` rules for `setjmp`, `memset`, `memcpy`, `memmove`, and `memcmp`.

Visible `libm/machine` assembly rule groups include:

- `i386` floating-point assembly helpers: `f_atan2`, `f_atan2f`, `f_frexp`, `f_frexpf`, `f_log`, `f_logf`, `f_log10`, `f_log10f`, `f_ldexp`, `f_ldexpf`, `f_tan`, and `f_tanf`.
- `nds32` square-root assembly helpers: `wf_sqrt` and `w_sqrt`.

The generic suffix rules are:

- `.c.o`, which compiles `$<` to `$@` through `$(COMPILE)` and writes dependency files under `$(DEPDIR)`.
- `.c.obj`, which is the Windows/Cygwin path-converting variant using `` `$(CYGPATH_W) '$<'` ``.

Visible `libc/argz` C object rules cover `argz_add`, `argz_add_sep`, `argz_append`, `argz_count`, `argz_create`, `argz_create_sep`, `argz_delete`, `argz_extract`, `argz_insert`, `argz_next`, `argz_replace`, `argz_stringify`, `buf_findstr`, `envz_entry`, `envz_get`, `envz_add`, `envz_remove`, `envz_merge`, and `envz_strip`.

Visible `libc/stdlib` C object rules begin with `__adjust`, `__atexit`, `__call_atexit`, `__exp10`, and the `.o` half of `__ten_mu`.

## Control Flow

There is no runtime control flow; control flow is make-time rule selection and shell execution.

For `.S` assembly targets, each explicit rule follows the same Automake pattern:

1. If `@am__fastdepCCAS_TRUE@` is enabled, invoke `$(CCAS)` with `$(DEFS)`, `$(DEFAULT_INCLUDES)`, `$(INCLUDES)`, archive-specific preprocessor flags such as `$(libc_a_CPPFLAGS)` or `$(libm_a_CPPFLAGS)`, global `$(CPPFLAGS)`, archive-specific assembler flags such as `$(libc_a_CCASFLAGS)` or `$(libm_a_CCASFLAGS)`, and global `$(CCASFLAGS)`.
2. Generate dependency output with `-MT`, `-MD`, `-MP`, and `-MF .../$(DEPDIR)/<object>.Tpo`.
3. Compile to the requested `.o` or `.obj` target.
4. Move the temporary dependency file from `.Tpo` to `.Po` through `$(am__mv)`.
5. If fast dependency mode is disabled but Automake dependency tracking is enabled, call `$(depcomp)` with `source=...`, `object=...`, `DEPDIR=$(DEPDIR)`, and `$(CCASDEPMODE)`.
6. If dependency tracking is unavailable, compile directly with `$(CCAS)` and no generated `.Po` dependency move.

For `.c` targets, the flow is the same shape but uses `$(CC)`, `$(libc_a_CFLAGS)` or `$(COMPILE)`, `$(CFLAGS)`, and `$(CCDEPMODE)`. The `.obj` variants wrap source paths with `$(CYGPATH_W)` so the compiler receives Windows-style paths when required.

Source lookup is controlled with shell tests. Unix `.o` rules use a `test -f 'relative/source' || echo '$(srcdir)/'` prefix, while `.obj` rules use an `if test -f ...; then $(CYGPATH_W) relative; else $(CYGPATH_W) $(srcdir)/relative; fi` form. This supports both in-tree and out-of-tree builds.

## State And Data Effects

The rules mutate build-tree state, not program state:

- Object outputs are written under paths such as `libc/machine/riscv/libc_a-memcpy-asm.o`, `libm/machine/i386/libm_a-f_log.o`, or `libc/argz/libc_a-argz_add.o`.
- Windows/Cygwin object variants are written with the same basename and `.obj` suffix.
- Dependency files are produced as temporary `*.Tpo` files in per-directory `$(DEPDIR)` folders and then atomically renamed to `*.Po`.
- Failed commands may leave stale or partial `*.Tpo`, `.o`, or `.obj` files depending on shell and compiler failure timing.
- No archive is created directly in this chunk; these objects are inputs to archive assembly rules outside the visible range.

Important state variables and generated substitutions include `@am__fastdepCCAS_TRUE@`, `@am__fastdepCCAS_FALSE@`, `@am__fastdepCC_TRUE@`, `@am__fastdepCC_FALSE@`, `@AMDEP_TRUE@`, `@AMDEPBACKSLASH@`, `@am__nodep@`, `$(DEPDIR)`, `$(am__mv)`, `$(depcomp)`, `$(CCASDEPMODE)`, `$(CCDEPMODE)`, `$(CYGPATH_W)`, `$(srcdir)`, and verbosity controls such as `$(AM_V_CPPAS)`, `$(AM_V_CC)`, and `$(AM_V_at)`.

## Dependencies

Tool dependencies visible in this chunk:

- `$(CCAS)` for preprocessing and assembling `.S` files.
- `$(CC)` and `$(COMPILE)` for compiling C files.
- `$(depcomp)` for non-fast dependency tracking.
- `$(am__mv)` for dependency-file promotion.
- `$(CYGPATH_W)` for `.obj` path conversion on Windows-like environments.
- Standard shell builtins and commands used by Automake recipes, especially `test`, `if`, `then`, `else`, `fi`, `echo`, and `sed`.

Flag dependencies visible in this chunk:

- Common flags: `$(DEFS)`, `$(DEFAULT_INCLUDES)`, `$(INCLUDES)`, `$(CPPFLAGS)`, `$(CFLAGS)`, and `$(CCASFLAGS)`.
- Archive-specific flags: `$(libc_a_CPPFLAGS)`, `$(libc_a_CFLAGS)`, `$(libc_a_CCASFLAGS)`, `$(libm_a_CPPFLAGS)`, and `$(libm_a_CCASFLAGS)`.

Source dependencies are the listed `.S` and `.c` files under `libc/machine`, `libm/machine`, `libc/argz`, and `libc/stdlib`. The actual source files are outside this Makefile chunk, and their compiled symbols determine the runtime API surface of the libraries.

## Risks And Invariants

- The chunk is generated by Automake. Manual edits are fragile because regeneration from `Makefile.am` can overwrite them.
- Every explicit target has a strict object/source/dependency naming invariant: `-MT`, `-MF`, `-c -o`, `source=...`, and `object=...` must all agree. A mismatch can compile successfully while leaving broken dependency tracking or updating the wrong object.
- `.o` and `.obj` rules intentionally differ in source-path handling. Removing `$(CYGPATH_W)` from `.obj` rules can break Windows/Cygwin builds; adding it to `.o` rules can break POSIX builds.
- The dependency temp file suffix `.Tpo` and final `.Po` naming are part of Automake's incremental rebuild behavior. Incomplete moves can cause unnecessary rebuilds or missed rebuilds.
- The `libc_a_` and `libm_a_` object prefixes identify archive-specific objects. Renaming them would affect archive dependency lists elsewhere in the generated file.
- `@...@` condition markers are configure-time substitutions. Treating them as literal shell syntax outside the configured Makefile context would be incorrect.
- The range starts and ends inside larger rule sequences, so local parsing can falsely report incomplete recipes unless neighboring chunks are considered.

## Unresolved Cross-Chunk References

- Lines before 19172 contain the start of `libc/machine/necv70/libc_a-setjmp.o`, including the target header and fast-dependency compile command. This chunk starts at the dependency-file move line for that rule.
- Lines after 20759 contain the `.obj` rule for `libc/stdlib/__ten_mu.c` and then continue through additional `libc/stdlib` object rules.
- Aggregate variables and targets that consume these objects, such as `libc_a_OBJECTS`, `libm_a_OBJECTS`, archive creation rules, install rules, and clean rules, are outside this chunk.
- Definitions for common Automake variables such as `COMPILE`, `CCAS`, `DEPDIR`, `depcomp`, `am__mv`, verbosity variables, and dependency-mode conditionals are outside this range.
- The corresponding `Makefile.am` source that generated these rules is outside the requested slice, so the authoritative list-maintenance point for adding or removing object rules is not visible here.
