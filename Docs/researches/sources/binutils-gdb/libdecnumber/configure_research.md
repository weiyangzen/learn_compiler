# Research: sources/binutils-gdb/libdecnumber/configure

Source group: `group-000517-7ee8c48fcd98`
Grouped report: `Docs/researches/groups/group-000517-7ee8c48fcd98_research.md`

## `sources/binutils-gdb/libdecnumber/configure`
- Generated Autoconf 2.69 shell script for configuring `libdecnumber`; this is the executable build entrypoint, but it is derived artifact rather than the maintenance source of truth.
- Purpose: probe the host/build/target environment, choose tools (`CC`, `CPP`, `RANLIB`, `grep`, `egrep`, autotools helpers), validate shell behavior, and emit `config.status`, `config.h` from `config.in`, `Makefile`, and generated `gstdint.h`.
- Important configuration knobs visible here: `--enable-decimal-float={no,yes,bid,dpd}`, `--enable-maintainer-mode`, `--enable-host-shared`, `--enable-host-pie`, `--enable-werror-always`, standard triplets (`--build/--host/--target`), and install-prefix variables. `PICFLAG` becomes `-fPIC` or `-fPIE`; `ADDITIONAL_OBJS` adds `$(bid_OBJS)` only for BID mode.
- Target-sensitive logic is substantial: decimal float defaults vary by canonical target, x86/aarch64 families default to `bid`, others typically `dpd`, unsupported targets warn and disable. Endianness detection sets `WORDS_BIGENDIAN`. The script also derives/falls back fixed-width integer typedef support and synthesizes `gstdint.h` when system headers are incomplete.
- Dependencies: external helper scripts in `..`/`$srcdir/..` (`install-sh`, `config.guess`, `config.sub`, `missing`), compiler/preprocessor toolchain, and macro-expanded logic originating from `configure.ac` plus macros in `../config`. It assumes `decNumber.h` exists to locate the source tree.
- Integration role: this is the ABI/build-contract layer between libdecnumber sources and the surrounding GCC/binutils build. Its outputs directly control conditional compilation (`config.h`), integer type availability (`gstdint.h`), code generation mode (`PICFLAG`), and which decimal backend objects are linked.
- Risks and study notes: generated scripts are noisy and repetitive, so debugging should map behavior back to `configure.ac`; manual edits here are fragile and likely to be overwritten. Header/type detection is complex and portability-driven, which is useful context for any later integer-width or endian bug, especially in cross builds where compile-only heuristics replace run tests.
