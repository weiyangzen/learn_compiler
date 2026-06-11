# Research: sources/bpf-next/rust/kernel/fs/file.rs

Source group: `group-004164-dae210929a1a`
Grouped report: `Docs/researches/groups/group-004164-dae210929a1a_research.md`

## `sources/bpf-next/rust/kernel/fs/file.rs`
- Purpose: Rust wrappers for kernel `struct file`, fd lookup/installation, file flags, and thread-safety distinctions around `fdget_pos`.
- Important symbols: `File` vs `LocalFile`; `flags` module; `LocalFile::fget`, `assume_no_fdget_pos`, `cred`, `flags`; `FileDescriptorReservation`; `BadFdError`.
- Dependencies/integration: wraps `fget/get_file/fput`, fd reservation APIs, and `struct file` fields; integrates with `ARef`/`AlwaysRefCounted` and `Credential`.
- Risks/study notes: the key invariant is whether any active `fdget_pos` bypassed `f_pos_lock`; `LocalFile -> File` conversion is `unsafe` because violating it can create file-position races; fd reservations are intentionally `!Send` via `NotThreadSafe` so `current` does not change between reserve/install.
