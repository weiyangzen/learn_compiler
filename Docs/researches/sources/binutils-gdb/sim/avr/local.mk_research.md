# Research: sources/binutils-gdb/sim/avr/local.mk

Source group: `group-000594-e73382b89608`
Grouped report: `Docs/researches/groups/group-000594-e73382b89608_research.md`

## `sources/binutils-gdb/sim/avr/local.mk`
Purpose: Automake fragment describing how the AVR simulator library and helper executable are built.

Important symbols/configuration:
- Builds `%D%/libsim.a` and `%D%/run`.
- `nodist_%C%_libsim_a_SOURCES = %D%/modules.c` marks generated/non-distributed sources.
- `%C%_libsim_a_LIBADD` links:
  - `%D%/interp.o`
  - common simulator objects via `$(SIM_NEW_COMMON_OBJS)`
  - hardware-device objects via `$(SIM_HW_DEVICES)`
  - `%D%/sim-resume.o`
- All objects and `LIBADD` entries depend on `%D%/hw-config.h`.
- Custom compile rule for `%D%/%.o: common/%.c`.
- Explicit override for `%D%/modules.o: %D%/modules.c` to avoid an incorrect wildcard match to `common/modules.c`.

Dependencies:
- Automake substitution variables `%C%`, `%D%`
- Shared simulator build variables such as `common_libcommon_a_SOURCES`, `SIM_NEW_COMMON_OBJS`, `SIM_HW_DEVICES`, `SIM_COMMON_LIBS`, `SIM_COMPILE`.

Integration role:
- Wires the AVR backend (`interp.o`) into the shared simulator build system and produces a standalone `run` program linked against the AVR-specific `libsim.a`.

Risks:
- The explicit `modules.o` override shows there is a known wildcard/path-resolution footgun in the common build rules.
- This file depends heavily on higher-level make variables not shown here; incorrect upstream definitions will silently change what the AVR simulator links against.

Study notes:
- This is a thin target description, not logic-heavy code.
- The most informative part is the composition of `libsim.a`: it shows `interp.o` is the AVR-specific core layered on shared sim infrastructure.
