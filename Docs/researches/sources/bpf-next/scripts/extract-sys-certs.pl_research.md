# Research: sources/bpf-next/scripts/extract-sys-certs.pl

Source group: `group-004185-cff8d419c085`
Grouped report: `Docs/researches/groups/group-004185-cff8d419c085_research.md`

## `sources/bpf-next/scripts/extract-sys-certs.pl`
- Purpose: extracts the built-in system certificate blob from a `vmlinux` image by combining section-table and symbol information.
- Important symbols/configuration: parses `objdump -h` for section ranges, `nm` or optional `System.map` for `__cert_list_start` and `system_certificate_list_size`, then reads raw bytes from the containing section and writes them to the target keyring file.
- Dependencies: Perl, `Math::BigInt`, `objdump`, `nm`, and filesystem seek/read/write support.
- Integration role: offline extraction tool for kernel embedded cert lists, especially when raw symbol/file offsets need to be correlated manually.
- Risks and study notes: heavily depends on external tool output formats; size is read as `unpack 'L!'`, which is native-endian/platform-sized Perl interpretation rather than an explicitly fixed-endian ELF field decode.
