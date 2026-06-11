# Research: sources/bpf-next/samples/rust/rust_dma.rs

Source group: `group-004181-831a7966c657`
Grouped report: `Docs/researches/groups/group-004181-831a7966c657_research.md`

## `sources/bpf-next/samples/rust/rust_dma.rs`
- Purpose / key symbols: PCI DMA sample for QEMU `pci-testdev`; allocates coherent DMA memory `Coherent<[MyStruct]>`, fills test values via `dma_write!`, builds an `SGTable<Owned<VVec<u8>>>`, and validates the coherent buffer on drop via `check_dma`.
- Dependencies / integration / risks / study notes: depends on PCI probe, DMA mask setup, coherent allocation, scatterlist helpers, and page sizing; integration role is “probe allocates/maps, drop validates/unwinds”; visible risk is intentional assert-heavy behavior in `drop` (`assert!(self.check_dma().is_ok())`), which makes it more of a correctness/demo harness than production-style teardown.
