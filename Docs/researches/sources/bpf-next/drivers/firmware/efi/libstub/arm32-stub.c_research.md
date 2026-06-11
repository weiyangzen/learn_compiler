# Research: sources/bpf-next/drivers/firmware/efi/libstub/arm32-stub.c

Source group: `group-001295-769f412f61fb`
Grouped report: `Docs/researches/groups/group-001295-769f412f61fb_research.md`

## `sources/bpf-next/drivers/firmware/efi/libstub/arm32-stub.c`
- Purpose: ARM32 EFI stub platform checks, CPU-state preservation, and kernel image placement logic.
- Important symbols: `efi_entry_state`, `check_platform_features()`, `efi_handle_post_ebs_state()`, `handle_kernel_image()`, installed config table `LINUX_EFI_ARM_CPU_STATE_TABLE_GUID`.
- Dependencies: EFI boot services, ARM CPSR/SCTLR access, LPAE capability probing, image layout constants like `TEXT_OFFSET` and `MAX_UNCOMP_KERNEL_SIZE`.
- Integration role: ARM32-specific pre-boot setup and relocation logic before entering the decompressed kernel.
- Risks: relocation math intentionally exploits unused slack before `TEXT_OFFSET`; understanding reserved vs freed subranges is important. LPAE compatibility is enforced only when that kernel option is enabled.
