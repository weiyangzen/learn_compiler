# Research: sources/binutils-gdb/sim/m32r/local.mk

Source group: `group-000622-08ee947958c3`
Grouped report: `Docs/researches/groups/group-000622-08ee947958c3_research.md`

## `sources/binutils-gdb/sim/m32r/local.mk`
Purpose: Automake fragment for building the m32r simulator, including generated CGEN outputs and device models.

Important symbols/configuration: `%C%_libsim_a_LIBADD` pulls in three CPU-family implementations (`m32r`, `m32rx`, `m32r2`) with their decode/model/main-loop objects. `%C%_SIM_EXTRA_HW_DEVICES = m32r_cache m32r_uart` ensures those devices are linked. `stamp-mloop*` rules invoke `$(CGEN_GEN_MLOOP)` with CPU-specific options; notably `m32rxf` and `m32r2f` use `-parallel-write` and separate semantic switch files. `cgen-cpu-decode*` rules generate `decode*.c/.h`, `model*.c`, and switch files with `with-scache with-profile=fn`.

Dependencies: integrates Automake variables, common simulator sources, CGEN generation scripts, and generated headers like `eng.h/engx.h/eng2.h`.

Integration role: this file is the build graph tying handwritten support code, generated decoder/model code, and device modules into `libsim.a` and the local `run` binary.

Risks: build correctness depends on CGEN regeneration discipline; stale generated files can desync from handwritten assumptions. The comments already flag `mono` usage as WIP. Three closely related CPU variants increase duplication and regeneration surface.

Study notes: this file is the quickest way to understand which sources are generated versus handwritten and which features differ by CPU family, especially parallel-write support for `m32rxf`/`m32r2f`.
