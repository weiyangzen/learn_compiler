# Research: sources/bpf-next/drivers/firmware/efi/libstub/file.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/file.c`
- Purpose: locate and load files referenced from EFI load options or built-in command line, mainly for `initrd=` and `dtb=`.
- Important symbols/config: `EFI_READ_CHUNK_SIZE`, `find_file_option()`, `efi_open_device_path()`, `efi_open_volume()`, `efi_open_file()`, `handle_cmdline_files()`.
- Dependencies: EFI Simple File System/File protocols, optional DevicePathFromText protocol, built-in `CONFIG_CMDLINE`, allocation helpers, `efi_nochunk`.
- Integration role: shared file loader used by initrd and DTB code; supports concatenating multiple file arguments into one allocation.
- Risks/study notes: chunked reads work around buggy firmware but can also trigger other firmware bugs; parsing is simple LILO-style and stops file names on spaces/newlines; concatenation may reallocate and copy repeatedly; device-path loading falls back to kernel image volume.
