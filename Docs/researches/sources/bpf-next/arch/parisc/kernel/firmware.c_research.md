# Research: sources/bpf-next/arch/parisc/kernel/firmware.c

Source group: `group-000803-713d0744f79e`
Grouped report: `Docs/researches/groups/group-000803-713d0744f79e_research.md`

## `sources/bpf-next/arch/parisc/kernel/firmware.c`
- Purpose: central PA-RISC PDC/IODC wrapper layer. It serializes firmware calls, translates between kernel virtual/physical pointers, hides 32-bit vs 64-bit firmware width differences, and exposes many `pdc_*` helpers used by boot, inventory, power, console, storage, PCI, memory, and PAT code.
- Important symbols/config: `pdc_lock` guards firmware entry and shared result buffers `pdc_result`/`pdc_result2`; `mem_pdc_call(...)` dispatches to `real32_call` or `real64_call` based on `CONFIG_64BIT` and `parisc_narrow_firmware`; `f_extend()` and `convert_to_wide()` repair narrow-firmware addresses/results for 64-bit kernels; `set_firmware_width()` probes `PDC_MODEL_CAPABILITIES`; `real32_call()`/`real64_call()` build ABI-specific real-mode stack frames (`struct narrow_stack` / `struct wide_stack`) for assembly trampolines.
- Dependencies: heavy dependence on `PAGE0`, `asm/pdc.h`, `asm/pdcpat.h`, and many PDC opcodes/constants; callers must pass buffers suitable for firmware DMA-like writes and many wrappers use `__pa()` on caller buffers or temporary static buffers.
- Integration role: this is the firmware syscall boundary for the arch. `inventory.c` uses system-map/PAT/memory queries from here; `head.S` and `hpmc.S` rely on the underlying real-mode call ABI; console and panic paths use `pdc_iodc_print`, `pdc_iodc_getc`, and soft-power/reset helpers; SMP/PAT code uses CPU/cell/IRT routines here.
- Risks/study notes: correctness depends on strict locking and buffer reuse discipline; several wrappers copy arbitrary lengths into static buffers (`pdc_chassis_info`, `pdc_stable_*`, `pdc_iodc_read`) and assume caller-provided sizes are firmware-safe; many calls have legacy fallback semantics and mixed return conventions; narrow-firmware-on-64-bit support is subtle, especially where returned arrays contain addresses (`pdc_mem_pdt_read_entries()` explicitly warns against narrow mode).
