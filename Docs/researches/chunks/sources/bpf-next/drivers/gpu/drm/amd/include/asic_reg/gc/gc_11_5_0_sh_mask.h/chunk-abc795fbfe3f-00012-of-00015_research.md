## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

This chunk is a hardware register bitfield header for AMD GC 11.5.0. It contains only C preprocessor `#define`s mapping register field names to bit shifts and masks. There are no functions, types, includes, conditionals, or executable logic visible.

Important symbol patterns:

- `*_SHIFT` defines the starting bit position of a register field.
- `*_MASK` defines the field mask, usually as a 32-bit hexadecimal constant with `L` suffix.
- Most performance counter select registers use repeated layouts:
  - `PERF_SEL` at shift `0x0`, mask `0x000003FFL`
  - optional `PERF_SEL1` at shift `0xa`, mask `0x000FFC00L`
  - optional `CNTR_MODE` at shift `0x14`, mask `0x00F00000L`
  - `PERF_MODE1` / `PERF_MODE` in the high nibbles.
- Shader queue counters `SQ_PERFCOUNTER0_SELECT` through `SQ_PERFCOUNTER15_SELECT` use a narrower `PERF_SEL_MASK` of `0x000001FFL` and include `SPM_MODE`.
- Thread trace registers define buffer base/size, control, token masks, write pointer, status, draw/marker counters, and dropped counter fields.
- RLC SPM/perfmon symbols cover ring base/size/pointers, mux select data, accumulation RAM/control/status, pause/status, clock counts, RSPM request/return paths, and perfmon controls.
- Later address blocks visible in the chunk include `gc_grtavfs_grtavfs_dec`, `gc_grtavfsdec`, `gc_cphypdec`, and `gc_rlcdec`.

Integration role: this header is meant to be consumed by AMD GPU driver code that programs MMIO/register fields. Callers combine these masks and shifts with register values to set performance counters, shader/thread tracing, RLC power/clock behavior, firmware/microcode address/data registers, doorbells, and power-gating controls.

Dependencies are implicit rather than explicit in this chunk: it depends on C preprocessing and on external code knowing the corresponding register addresses and access primitives. The visible file does not provide register offsets, read/write helpers, or validation.

Risks and study notes:

- These constants are hardware-contract data; a one-bit error can misprogram counters, tracing, clock/power state, firmware memory windows, or doorbells.
- Reserved-field masks are present in many registers. Driver code should avoid writing reserved bits unless the hardware spec requires it.
- Several register families look repetitive but not identical; copying layouts between blocks is risky. For example, some counters omit `PERF_SEL1`, some use `COUNTER_MODE` instead of `PERF_MODE`, and some `SELECT1` blocks order `PERF_MODE2`/`PERF_MODE3` differently.
- The chunk starts mid-definition and ends mid-register group, so file guards, earlier symbols, later symbols, and any generation metadata are not visible here.
