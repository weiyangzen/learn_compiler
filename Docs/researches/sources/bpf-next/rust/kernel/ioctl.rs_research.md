# Research: sources/bpf-next/rust/kernel/ioctl.rs

Source group: `group-004164-dae210929a1a`
Grouped report: `Docs/researches/groups/group-004164-dae210929a1a_research.md`

## `sources/bpf-next/rust/kernel/ioctl.rs`
- Purpose: Rust equivalents of standard `_IOC` ioctl number construction/decomposition macros.
- Important symbols: `_IOC`, `_IO`, `_IOR<T>`, `_IOW<T>`, `_IOWR<T>`, `_IOC_DIR`, `_IOC_TYPE`, `_IOC_NR`, `_IOC_SIZE`.
- Dependencies/integration: depends on `uapi::_IOC_*` masks/shifts and `build_assert!` for const-time range validation.
- Risks/study notes: ABI-critical because ioctl numbers encode direction/type/number/size; generic `_IOR/_IOW/_IOWR` tie encoded size directly to `size_of::<T>()`.
