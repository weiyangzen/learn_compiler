# Research: sources/bpf-next/drivers/firmware/efi/libstub/efi-stub-helper.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/efi-stub-helper.c`
- Purpose: shared early-boot EFI stub helpers for option parsing, load-option quirks, TPM/CC measurements, command-line conversion, initrd loading, boot-services exit, config-table lookup, key wait, and post-load image remapping.
- Important symbols/config: global knobs `efi_nochunk`, `efi_nokaslr`, `efi_novamap`, `efi_mem_encrypt`, private flags `efi_noinitrd`, `efi_nosoftreserve`, `efi_disable_pci_dma`; `efi_parse_options()` handles `nokaslr`, `quiet`, `noinitrd`, `no5lvl`, `mem_encrypt=`, `efi=...`, `video=efifb:...`.
- Dependencies: EFI boot/runtime services via `efi_bs_call()`/`efi_call_proto()`, command-line helpers like `next_arg()`/`parse_option_str()`, TPM2/CC measurement protocols, initrd file/device-path loaders, `efi_get_memory_map()`, graphics option parser.
- Integration role: central glue used by multiple arch stubs before handoff; feeds later stages with parsed policy, sanitized load options, config-table installed initrd, measured events, and a compliant `ExitBootServices()` sequence.
- Risks/study notes: `efi=` parsing overwrites some booleans rather than accumulating; `efi_load_option_unpack()` is strict and rejects malformed vendor firmware descriptors; `efi_exit_boot_services()` retries only once per spec; `efi_convert_cmdline()` truncates at last safe whitespace boundary; `efi_remap_image()` depends on firmware memory-attribute protocol correctness.
