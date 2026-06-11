# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/io.h

Source group: `group-002645-df945c291692`
Grouped report: `Docs/researches/groups/group-002645-df945c291692_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/io.h`
- Purpose: low-level MMIO and SRAM access helpers for Falcon/EF10-era devices, including the locking rules required by the Bus Interface Unit when accessing wide CSRs and SRAM.
- Core design: 128-bit CSR reads/writes and 64-bit SRAM accesses are serialized with `efx->biu_lock` because the BIU buffers partial writes and interleaved accesses can lose data. Narrow 32-bit writes use unlocked helpers when hardware semantics allow it.
- Important helpers: `efx_writeo()`/`efx_reado()` for 128-bit CSRs, `efx_sram_writeq()`/`efx_sram_readq()` for 64-bit SRAM words, `efx_writed()`/`efx_readd()` for 32-bit CSRs, table wrappers `efx_writeo_table()`/`efx_reado_table()`, and page-mapped queue helpers `efx_writeo_page()`, `efx_writed_page()`, `efx_writed_page_locked()`.
- Hardware-specific configuration: `EFX_USE_QWORD_IO` enables 64-bit raw accesses on 64-bit platforms; `EFX_USE_PIO` is gated to x86_64 with write-combining support. `EFX_DEFAULT_VI_STRIDE` and `EF100_DEFAULT_VI_STRIDE` define page spacing for per-VI register windows.
- Integration role: `farch.c` relies on these helpers for all register programming, especially queue doorbells and buffer-table writes. The special handling for RX/TX descriptor update registers matches the pseudo-register definitions from `farch_regs.h`.
- Risks: bypassing the lock for ordinary 128-bit/SRAM accesses can corrupt unrelated registers; the page-write macros hard-code allowed register offsets via `BUILD_BUG_ON_ZERO`, so wrong callsites fail at build time rather than runtime; the timer-command special case shows that some page-0 writes still require explicit locking despite being 32-bit.
- Study notes: the long opening comment is the key artifact here. It explains why the helper split exists and why certain registers are safe to write only via their high dword or via special page-mapped paths.
