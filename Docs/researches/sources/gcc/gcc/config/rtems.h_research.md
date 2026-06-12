# Research: sources/gcc/gcc/config/rtems.h

## Purpose
This header supplies GCC configuration common to RTEMS targets. It adjusts startup and termination object selection, library grouping, type policy, and TLS defaults so targets can link against RTEMS runtime conventions.

## Important APIs/Data Structures
- `RTEMS_STARTFILE_SPEC` and `RTEMS_ENDFILE_SPEC` define the standard RTEMS crt object sequence.
- `STARTFILE_SPEC` inserts a dummy `crt0` for non-`qrtems` builds and uses the RTEMS start files when `-qrtems` is active.
- `ENDFILE_SPEC` appends RTEMS end files and, unless `-qnolinkcmds` is present, `-T linkcmds%s`.
- `LIB_SPEC` switches between a normal C-library selection and an RTEMS group containing `-lrtemsbsp -lrtemscpu -latomic -lc -lgcc`.
- Additional policy macros set `TARGET_POSIX_IO`, `TARGET_HAVE_LIBATOMIC`, `STDINT_LONG32`, and `OS_CC1_SPEC` to default TLS to `local-exec`.

## Control Flow
The header is entirely spec-driven. Its "flow" is the driver's option selection: `-qrtems` changes startup, endfile, and library behavior, while `-qnolinkcmds` suppresses the default linker script injection. Outside that, the file mainly changes static defaults for integer typedef selection and TLS model selection.

## Dependencies
- The file depends on the GCC driver spec language and on RTEMS runtime artifacts like `crti`, `crtbegin`, `crtend`, `crtn`, `linkcmds`, `librtemsbsp`, and `librtemscpu`.
- It references target integer-size macros such as `INT_TYPE_SIZE` and `LONG_TYPE_SIZE`.

## Integration Points
- This header is a cross-target OS layer rather than a CPU-specific backend file. It plugs RTEMS conventions into whatever target architecture includes it.
- The explicit `-latomic` in the RTEMS library group is an integration hint that atomic runtime support is expected to be present for RTEMS links.

## Risks
- The dummy `crt0` behavior is intentional for autoconf-style probing, but it can mask startup mismatches if users do not notice when they are or are not in `-qrtems` mode.
- Injecting `-T linkcmds%s` by default is convenient but can conflict with customized link scripts.
- Changing `OS_CC1_SPEC` affects TLS model defaults project-wide for RTEMS targets.

## Test/Build Signals
- Successful `-qrtems` links should pull the grouped BSP/CPU/atomic/C/gcc libraries and the expected crt files.
- Non-RTEMS probe builds should still link through the dummy `crt0`.
- A useful validation signal is whether TLS code compiles without an explicit `-ftls-model` and receives `local-exec`.
