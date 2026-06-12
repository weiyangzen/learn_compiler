# Research: sources/gcc/libgcc/config/sol2/gmon.c

## Purpose
Implements Solaris-compatible gprof runtime support: buffer allocation, arc counting, assembly `mcount` shims for several architectures, and `gmon.out` emission at process exit.

## Important APIs/Data Structures
- Functions: monstartup, _mcleanup, internal_mcount, moncontrol.
- Key macros/constants: HISTFRACTION, HISTCOUNTER, HASHFRACTION, ARCDENSITY, MINARCS, ROUNDDOWN, ROUNDUP, SCALE_1_TO_1, MSG, TOLIMIT.
- Types/data structures: phdr, tostruct, rawarc.
- External helper dependencies declared here: monstartup, _mcleanup.
- Included headers: "tconfig.h", "tsystem.h", "auto-target.h", <fcntl.h>.
- Important data structures: `struct phdr`, `struct tostruct`, and `struct rawarc`, which together hold histogram metadata and call-graph arcs.

## Control Flow
1. `monstartup` allocates histogram and call-arc buffers with `sbrk`, computes scaling factors, and enables sampling through `profil`.
2. Architecture-specific `_mcount` shims save volatile state and forward `(selfpc, frompc)` to `internal_mcount`.
3. `internal_mcount` updates the per-call-site arc chain, moving hot arcs to the front and halting profiling on overflow.
4. `_mcleanup` stops profiling and serializes the histogram plus raw arc records into `gmon.out` or `$PROFDIR/...`.

## Dependencies
- Direct headers: "tconfig.h", "tsystem.h", "auto-target.h", <fcntl.h>.
- External symbols/helpers: monstartup, _mcleanup.
- Depends on Unix process/runtime services including `sbrk`, `profil`, `write`, `creat`, `getenv`, `dl`-adjacent process state, and architecture-specific `_mcount` call conventions.

## Integration Points
- Exposes libgcc/runtime entrypoints such as monstartup, _mcleanup, internal_mcount, moncontrol for compiler-emitted calls or runtime startup hooks.
- Integrates with Solaris CRT startup and profiling instrumentation conventions rather than the generic ELF startup path.

## Risks
- Profiling state is process-global and not thread-safe; recursive `mcount`, buffer exhaustion, or allocation failure degrade coverage or disable profiling entirely.

## Test/Build Signals
- Build signal: this file is compiled only for its target/configuration slice, so successful assembly/compilation is an immediate target-support indicator.
- Test signal: validated by profiling-enabled links and by successful creation of `gmon.out`/`PROFDIR` output in instrumented programs.
