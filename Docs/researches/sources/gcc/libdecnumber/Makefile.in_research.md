# Research: sources/gcc/libdecnumber/Makefile.in

## Purpose
This `Makefile.in` is the Autoconf input for building `libdecnumber.a`. It defines how the decimal core objects, the selected decimal float encoding implementation, and the BID helper objects are compiled and archived.

## Important APIs/Data Structures
The file is declarative rather than procedural. The key build variables are `enable_decimal_float`, `libdecnumber_a_OBJS`, `libdecnumber_a_SOURCES`, `bid_OBJS`, `ALL_CFLAGS`, and `COMPILE`. The important targets are `all`, `libdecnumber.a`, the per-object dependency rules for `decimal32`, `decimal64`, `decimal128`, `bid2dpd_dpd2bid`, and the `host-ieee*` files, plus the Autotools regeneration targets such as `config.status`, `configure`, and `aclocal.m4`.

## Control Flow
Normal build flow starts at `all`, which depends on `libdecnumber.a`. Archive creation removes any existing archive, runs `$(AR)` over `$(libdecnumber_a_OBJS)`, then runs `$(RANLIB)`. For decimal objects, the selected source directory comes from `$(enable_decimal_float)`, so the same object names can be built from either `dpd/` or `bid/`. Configuration regeneration flows from `Makefile.in` and `configure.ac` through `configure`, `config.status`, `config.h`, and `Makefile`.

## Dependencies
The file depends on standard Autotools substitutions such as `@CC@`, `@CFLAGS@`, `@enable_decimal_float@`, and maintainer tools such as `aclocal`, `autoconf`, and `autoheader`. It names direct source dependencies on `decContext.*`, `decNumber.*`, the decimal wrapper headers, `bid/bid2dpd_dpd2bid.[ch]`, and the `bid/host-ieee*.c` bridge files.

## Integration Points
The main integration seam is `enable_decimal_float`, which selects the implementation family for the public `decimal32/64/128` object files. The BID conversion support is compiled separately through `bid2dpd_dpd2bid.o` and the host conversion objects. The file also integrates with GCC-wide configuration macros through `../config/*.m4` and `configure.ac`.

## Risks
The build is sensitive to the value of `enable_decimal_float`; a wrong substitution changes which implementation backs the common object names. The dependency list includes `decimal128Local.h` only for `decimal128`, so local header drift could affect only one precision path. `bid_OBJS` is declared but not added to `libdecnumber_a_OBJS` here, which means consumers must understand whether those objects are pulled in elsewhere or this list is intentionally informational.

## Test/Build Signals
The file provides explicit compile rules for all listed BID files, which is a strong signal that they are expected build inputs even when the main decimal implementation is selected by configuration. There are placeholder `check` and `installcheck` targets but no test commands, so validation is build-centric rather than test-centric in this file.
