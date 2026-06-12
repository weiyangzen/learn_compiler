# Research: sources/coccinelle/demos/spp/Makefile

## Purpose
A focused build script for preprocessing demos through the `spp` tool. It encodes how `test.c`, `test2.c`, and `test.h` are turned into `.o` outputs using `../../tools/spp`.

## Important APIs/Data Structures
- Declared make targets include `all`, `test`, `test.o`, `test2.o`, `clean`.

## Control Flow
The make graph runs `clean` first through the `all` target, then builds `test.o` and `test2.o` with `CC=../../tools/spp` and `LD=cat`. Dependencies are explicit and shallow.

## Dependencies
- It depends on `../../tools/spp`, `test.cocci` or `testpy.cocci` through `CFLAGS`, and the local `test.c`/`test.h`/`test2.c` files.

## Integration Points
The file participates in the `spp` preprocessing demo, either as input source, header context, or build recipe that shows how semantic-patch preprocessing is wired.

## Risks
Build scripts here assume surrounding tools and directory layout are already correct; failures are often environmental rather than logical.

## Test/Build Signals
The main signal is whether the declared targets execute cleanly with the expected tools installed and the surrounding demo assets present.
