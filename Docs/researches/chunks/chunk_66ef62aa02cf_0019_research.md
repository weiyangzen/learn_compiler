# Chunk Research: chunk_66ef62aa02cf_0019

Source: `sources/newlib-cygwin/newlib/Makefile.in`  
Line range: 39222-40966

## Scope

This chunk is a generated Automake compile-rule block for `libm.a` object members. It contains repeated single-source compilation rules for C sources under `libm/math` and `libm/common`, producing archive-member object files named with the `libm_a-` prefix. The chunk starts inside the recipe for `libm/math/libm_a-s_signif.o` and ends inside the recipe for `libm/common/libm_a-sf_exp10.obj`, so both boundaries depend on adjacent chunks for complete target context.

Within this range there are 249 explicit target headers: 124 `.o` targets and 125 `.obj` targets. The extra `.obj` target count is because the chunk includes `libm/math/libm_a-s_signif.obj` while the corresponding `.o` target header is just before the chunk. The target paths split into 147 `libm/math` targets and 102 `libm/common` targets.

## APIs And Build Targets

The "APIs" exposed by this chunk are Makefile targets, not C functions. Each target maps one C source to one object artifact for the static math library build. For most source files, Automake emits two platform variants:

- POSIX-like object target: `.../libm_a-<stem>.o: <source>.c`
- Windows-style object target: `.../libm_a-<stem>.obj: <source>.c`

The `libm/math` portion covers double, float, wrapper, and kernel math sources:

- Existing target continuation: `libm/math/libm_a-s_signif.o` from `libm/math/s_signif.c`.
- Complete `libm/math` target pairs for `s_sin.c`, `s_tan.c`, `s_tanh.c`, `w_exp2.c`, `w_tgamma.c`, `kf_rem_pio2.c`, `kf_cos.c`, `kf_sin.c`, `kf_tan.c`.
- Double/float fdlibm-style implementation families for `ef_*`, including `ef_acos.c`, `ef_acosh.c`, `ef_asin.c`, `ef_atan2.c`, `ef_atanh.c`, `ef_cosh.c`, `ef_exp.c`, `ef_fmod.c`, `ef_tgamma.c`, `ef_hypot.c`, `ef_j0.c`, `ef_j1.c`, `ef_jn.c`, `ef_log.c`, `ef_log10.c`, `ef_pow.c`, `ef_rem_pio2.c`, `ef_remainder.c`, `ef_scalb.c`, `ef_sinh.c`, and `ef_sqrt.c`.
- Wrapper and reentrant-wrapper float families for `wf_*` and `wrf_*`, including `wf_acos.c`, `wf_acosh.c`, `wf_asin.c`, `wf_atan2.c`, `wf_atanh.c`, `wf_cosh.c`, `wf_exp.c`, `wf_fmod.c`, `wf_gamma.c`, `wrf_gamma.c`, `wf_hypot.c`, `wf_j0.c`, `wf_j1.c`, `wf_jn.c`, `wf_lgamma.c`, `wrf_lgamma.c`, `wf_log.c`, `wf_log10.c`, `wf_pow.c`, `wf_remainder.c`, `wf_scalb.c`, `wf_sinh.c`, `wf_sqrt.c`, `wf_sincos.c`, `wf_drem.c`, `wf_exp2.c`, `wf_tgamma.c`, and `wf_log2.c`.
- Float support sources `sf_asinh.c`, `sf_atan.c`, `sf_ceil.c`, `sf_cos.c`, `sf_erf.c`, `sf_fabs.c`, `sf_floor.c`, `sf_frexp.c`, `sf_ldexp.c`, `sf_signif.c`, `sf_sin.c`, `sf_tan.c`, and `sf_tanh.c`.
- One long-double math rule pair for `el_hypot.c`.

The `libm/common` portion begins at `libm/common/libm_a-s_finite.o` and includes common scalar, classification, rounding, and newer table-driven math implementation sources:

- Double/common support: `s_finite.c`, `s_copysign.c`, `s_modf.c`, `s_scalbn.c`, `s_cbrt.c`, `s_exp10.c`, `s_expm1.c`, `s_ilogb.c`, `s_infinity.c`, `s_isinf.c`, `s_isinfd.c`, `s_isnan.c`, `s_isnand.c`, `s_log1p.c`, `s_nan.c`, `s_nextafter.c`, `s_pow10.c`, `s_rint.c`, `s_logb.c`, `s_log2.c`, `s_fdim.c`, `s_fma.c`, `s_fmax.c`, `s_fmin.c`, `s_fpclassify.c`, `s_lrint.c`, `s_llrint.c`, `s_lround.c`, `s_llround.c`, `s_nearbyint.c`, `s_remquo.c`, `s_round.c`, `s_scalbln.c`, `s_signbit.c`, and `s_trunc.c`.
- Table-driven/common implementation files: `exp.c`, `exp2.c`, `exp_data.c`, `math_err.c`, `log.c`, `log_data.c`, `log2.c`, `log2_data.c`, `pow.c`, and `pow_log_data.c`.
- Float/common support at the end of the chunk: `sf_finite.c`, `sf_copysign.c`, `sf_modf.c`, `sf_scalbn.c`, `sf_cbrt.c`, and `sf_exp10.c`.

## Recipe Mechanics

Every complete recipe follows the same Automake dependency-tracking pattern:

- Fast dependency path, guarded by `@am__fastdepCC_TRUE@`, invokes `$(CC)` directly with `-MT`, `-MD`, `-MP`, and `-MF .../<object>.Tpo`, then compiles with `-c -o <object> <source>`.
- The next fastdep line moves the temporary dependency file from `.Tpo` to `.Po` using `$(AM_V_at)$(am__mv)`.
- Slow dependency path, guarded by `@AMDEP_TRUE@@am__fastdepCC_FALSE@`, sets `source='<source>'`, `object='<object>'`, `libtool=no`, then invokes `DEPDIR=$(DEPDIR) $(CCDEPMODE) $(depcomp)`.
- No-dependency or non-fastdep compile path, guarded by `@am__fastdepCC_FALSE@`, invokes `$(CC)` without explicit `-MD/-MP/-MF` flags and emits the same object path.

The compile command consistently uses:

- `$(DEFS)`
- `$(DEFAULT_INCLUDES)`
- `$(INCLUDES)`
- `$(libm_a_CPPFLAGS)`
- `$(CPPFLAGS)`
- `$(libm_a_CFLAGS)`
- `$(CFLAGS)`

For `.o` targets, the source path expression is the POSIX shell form:

- `` `test -f '<source>' || echo '$(srcdir)/'`<source> ``

For `.obj` targets, the source path expression is the Windows-aware form:

- `` `if test -f '<source>'; then $(CYGPATH_W) '<source>'; else $(CYGPATH_W) '$(srcdir)/<source>'; fi` ``

This distinction is the primary behavioral difference between `.o` and `.obj` targets in this chunk.

## Control Flow

Control flow is entirely make/autoconf conditional expansion:

- The target dependency triggers when the output object is stale relative to its single `.c` prerequisite.
- At configure time, Automake substitutions decide which guarded recipe lines are active. In a generated `Makefile`, either the fast dependency block or the slow/no-fastdep path is enabled.
- In fastdep builds, compilation and dependency generation happen in one compiler invocation, followed by an atomic-ish rename from `.Tpo` to `.Po`.
- In non-fastdep builds with dependency tracking, the `depcomp` wrapper mediates dependency generation using `CCDEPMODE`.
- In builds without dependency tracking, the plain compile line remains.

There is no branching among targets inside the chunk. Each target is independent except for shared compiler variables, shared dependency directories, and eventual archive membership managed outside this line range.

## State And Outputs

The persistent build outputs in this chunk are:

- Object files under `libm/math` and `libm/common`, named `libm_a-<source-stem>.o` or `libm_a-<source-stem>.obj`.
- Dependency files under `libm/math/$(DEPDIR)` or `libm/common/$(DEPDIR)`, with temporary `.Tpo` names renamed to stable `.Po` names.

Important transient state:

- `.Tpo` files are produced by compiler dependency generation and moved with `$(am__mv)`.
- `DEPDIR=$(DEPDIR)` is passed into `depcomp` for slow dependency generation.
- `source=...` and `object=...` shell variables are set inline for `depcomp`; they do not persist beyond the recipe line sequence.

Shared build state comes from variables defined outside this chunk, including `CC`, `DEFS`, `DEFAULT_INCLUDES`, `INCLUDES`, `libm_a_CPPFLAGS`, `CPPFLAGS`, `libm_a_CFLAGS`, `CFLAGS`, `DEPDIR`, `CCDEPMODE`, `depcomp`, `CYGPATH_W`, `AM_V_CC`, `AM_V_at`, and `am__mv`.

## Dependencies

Each target has exactly one explicit source prerequisite in this chunk. Header dependencies are intentionally not listed directly in these target headers; they are discovered through the compiler `-MD/-MP` path or through `depcomp` and then recorded in `.Po` files.

The compile recipes depend on:

- Autoconf substitution markers: `@am__fastdepCC_TRUE@`, `@am__fastdepCC_FALSE@`, `@AMDEP_TRUE@`, `@AMDEPBACKSLASH@`, and `@am__nodep@`.
- Automake helper scripts and variables: `$(depcomp)`, `$(am__mv)`, `$(AM_V_CC)`, and `$(AM_V_at)`.
- Platform path conversion via `$(CYGPATH_W)` for `.obj` target source arguments.
- Directory-specific flags from `libm_a_CPPFLAGS` and `libm_a_CFLAGS`, which are expanded based on target directory and source file elsewhere in the Makefile.

The C-source dependencies themselves are in `libm/math` and `libm/common`. The recipes assume those source paths may exist either in the build tree or under `$(srcdir)`, allowing in-tree and out-of-tree builds.

## Risks

- Boundary incompleteness: line 39222 starts after the target header and first compile line for `libm/math/libm_a-s_signif.o`; line 40966 ends before the final continuation lines for `libm/common/libm_a-sf_exp10.obj`. A parser that treats chunks independently could misclassify both boundary recipes.
- Generated-file fragility: manual edits to this block would likely be overwritten by Automake regeneration from `Makefile.am` inputs. Any durable change should be made in the generator inputs rather than this generated `Makefile.in`.
- Dependency-file collisions: `.o` and `.obj` variants for the same source use the same dependency basename, for example both `libm_a-s_sin.o` and `libm_a-s_sin.obj` write through `libm_a-s_sin.Tpo` to `libm_a-s_sin.Po`. This is standard Automake output, but concurrent builds that somehow request both variants in the same directory could contend on the same `.Tpo/.Po` path.
- Path conversion differences: `.obj` recipes route source paths through `$(CYGPATH_W)`, while `.o` recipes do not. Incorrect `CYGPATH_W` substitution or shell quoting issues would affect only the `.obj` path family.
- Hidden header dependencies: source headers are not visible in these target declarations. Correct incremental rebuilds rely on the active dependency tracking mode successfully creating and including `.Po` files elsewhere.
- Partial source availability: the shell source-path fallback assumes either `<source>` exists in the build tree or `$(srcdir)/<source>` exists. Missing generated or copied sources will fail at compile time, not during target selection.

## Unresolved Cross-Chunk References

- The full `libm/math/libm_a-s_signif.o` target starts before this chunk at line 39220. This chunk contains only the dependency-file move, slow-dep setup, and non-fastdep compile lines for that `.o` rule.
- The full `libm/common/libm_a-sf_exp10.obj` recipe continues after this chunk at lines 40967-40968, where the `DEPDIR=$(DEPDIR) $(CCDEPMODE) $(depcomp)` continuation and fallback compile command complete the rule.
- The archive target or object list that consumes these `libm_a-*` objects is outside this chunk. This range defines how individual objects are compiled but not how `libm.a` is assembled.
- Variable definitions for `libm_a_CPPFLAGS`, `libm_a_CFLAGS`, `DEPDIR`, `CCDEPMODE`, `depcomp`, `CYGPATH_W`, verbosity macros, and Automake condition substitutions are outside this chunk.
- Include of generated dependency `.Po` files is outside this chunk, so this range shows dependency file creation but not dependency file inclusion.
