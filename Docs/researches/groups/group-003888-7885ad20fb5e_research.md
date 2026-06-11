## `sources/bpf-next/include/uapi/sound/hdspm.h`
Purpose: UAPI for RME HDSPM ALSA hwdep/ioctl control: peak/RMS meters, config, LTC, status, version, and matrix mixer access. Key ABI is fixed-size arrays (`64` channels), stable enum-backed fields, and indirect mixer access via `struct hdspm_mixer_ioctl`; risk is strict userspace/kernel layout coupling and card-specific union growth.

## `sources/bpf-next/include/uapi/sound/intel/avs/tokens.h`
Purpose: token ID registry for Intel AVS topology/manifest serialization. Integration is parser-driven: token meaning depends on enclosing structure group, and some IDs are intentionally reused across conditional path/template sections, so code must interpret tokens contextually rather than assume global uniqueness.

## `sources/bpf-next/include/uapi/sound/sb16_csp.h`
Purpose: UAPI for SB16/AWE32 CSP microcode loading and runtime control. Important ABI points are mode/format/rate bitmasks, large `snd_sb_csp_microcode`, and the manual `_IOC()` definition for `LOAD_CODE` to bypass ioctl size-limit issues on some architectures; this is legacy and size-sensitive.

## `sources/bpf-next/include/uapi/sound/scarlett2.h`
Purpose: small hwdep UAPI for Focusrite Scarlett/Clarett protocol management, mainly protocol version, reboot, flash-segment selection/erase, and erase-progress polling. Integration is via versioned ioctl contract (`SCARLETT2_HWDEP_VERSION`); risk is that flash operations are destructive and segment IDs are fixed ABI.

## `sources/bpf-next/include/uapi/sound/sfnt_info.h`
Purpose: OSS-compatible soundfont patch and EMUX hwdep ABI definitions. Important symbols are patch operation types, rich voice/sample metadata structs, and EMUX ioctls; study the odd ioctl numbering at `0x84`, where `MEM_AVAIL` and `MISC_MODE` share the same command number, reflecting legacy ABI quirks.

## `sources/bpf-next/include/uapi/sound/skl-tplg-interface.h`
Purpose: Intel Skylake DSP topology private-data interface types shared with topology/token parsers. It defines control-type IDs, channel/sample/module enums, and packed algorithm blob header `skl_dfw_algo_data`; integration is with SST/SKL topology tokens, and risks are enum/value stability plus bitfield packing.

## `sources/bpf-next/include/uapi/sound/snd_ar_tokens.h`
Purpose: Qualcomm AudioReach topology token definitions plus a small private-data wrapper for module config blobs. Key content is the token namespace for subgraphs, containers, modules, interfaces, logging, and `audioreach_module_priv_data`; risk is parser dependence on exact numeric tokens and little-endian field layout.

## `sources/bpf-next/include/uapi/sound/snd_sst_tokens.h`
Purpose: Intel SST/SKL topology token namespace used in manifests and widget private data. It is mostly a flat ABI enum; notable study point is the preserved typo alias `SKL_TKL_U32_D0I3_CAPS`, which exists for compatibility and must not be “fixed” in consumers.

## `sources/bpf-next/include/uapi/sound/sof/abi.h`
Purpose: canonical SOF ABI version macros and compatibility tests. Integration is wide: all SOF headers/blobs can compare `SOF_ABI_VERSION` and `SOF_ABI_VERSION_INCOMPATIBLE`; risk is semantic-version discipline, since major mismatches are treated as incompatible.

## `sources/bpf-next/include/uapi/sound/sof/fw.h`
Purpose: SOF firmware file-format header: firmware signature, module headers, and block headers. Important symbols are `"Reef"`, `SND_SOF_FW_ABI`, block/module enums, and packed structs; integration is firmware loader/parser code, and risk is hard ABI/layout dependence on packed sizes and enum values.

## `sources/bpf-next/include/uapi/sound/sof/header.h`
Purpose: generic SOF header wrappers for non-IPC payloads and topology manifest TLVs. Key types are `sof_abi_hdr`, `sof_manifest_tlv`, and `sof_manifest`; integration is blob validation/versioning, with risks around packed/flexible-array layout and endianness (`__le16`, `__le32`) in manifest data.

## `sources/bpf-next/include/uapi/sound/sof/tokens.h`
Purpose: SOF topology token registry spanning buffers, DAIs, schedulers, components, SSP/DMIC/HDA/ALH/etc. Integration is tokenized topology parsing; study notes include ABI-retired tokens kept in comments and overlapping numeric ranges across component-specific namespaces, so token meaning is context-dependent.

## `sources/bpf-next/include/uapi/sound/tlv.h`
Purpose: generic ALSA control TLV type IDs plus declaration helpers/macros for dB scales, ranges, and channel maps. This is macro-heavy infrastructure rather than runtime code; risk is callers miscomputing embedded lengths/alignment, since TLV blocks are raw `unsigned int` arrays.

## `sources/bpf-next/include/uapi/sound/usb_stream.h`
Purpose: UAPI for ALSA USB streaming shared-memory/control structures. Key ABI is `usb_stream_config`, packet descriptors, flexible-array `inpacket[]`, and state enum; integration assumes both sides share exact struct layout and state-machine semantics.

## `sources/bpf-next/include/uapi/video/edid.h`
Purpose: minimal UAPI wrapper for passing raw 128-byte EDID blocks. Very small ABI surface: `struct edid_info { unsigned char dummy[128]; }`; risk is intentionally opaque naming, so meaning comes entirely from higher-level EDID consumers.

## `sources/bpf-next/include/uapi/video/sisfb.h`
Purpose: public ioctl/flag ABI for the SiS framebuffer driver, including display mode flags, info struct, and control commands. Key items are `sisfb_info`, `sisfb_cmd`, and many `_IOR/_IOW/_IOWR` commands; study note: `VB_DISPLAY_MODE` references `SINGLE_MODE/MIRROR_MODE/DUALVIEW_MODE`, which are not defined in this snippet and looks fragile if included standalone.

## `sources/bpf-next/include/uapi/video/uvesafb.h`
Purpose: UAPI structs for `uvesafb` v86/VBE interactions. Important symbols are virtual-86 register sets, task flags, and packed `vbe_ib`; integration is with userspace helpers/emulators, and risks are architecture/packing assumptions plus raw pointer-like VBE fields encoded as integers.

## `sources/bpf-next/include/uapi/xen/evtchn.h`
Purpose: ioctl ABI for `/dev/xen/evtchn`, covering bind/unbind/notify/restrict operations. Integration is event-channel device handling; risk is strong dependency on external Xen types like `domid_t` and on exact ioctl numbers/struct sizes.

## `sources/bpf-next/include/uapi/xen/gntalloc.h`
Purpose: ioctl ABI for grant allocation/deallocation and unmap notifications on `/dev/xen/gntalloc`. Key points are variable-length grant-ref arrays, offset-based `mmap()` handoff, and notification flags; risk is userspace needing to size buffers correctly around flexible-array patterns.

## `sources/bpf-next/include/uapi/xen/gntdev.h`
Purpose: richer grant-mapping/copy/dmabuf ABI for `/dev/xen/gntdev`. It exposes mapping tables, offset lookup, unmap notifications, grant-copy segments, and dmabuf import/export; risks are multiple external Xen/kernel types (`grant_ref_t`, `domid_t`, `__user`), variable-length payloads, and nuanced lifetime rules across `mmap`, `munmap`, and ioctls.

## `sources/bpf-next/include/uapi/xen/privcmd.h`
Purpose: ioctl ABI for privileged Xen operations such as hypercalls, foreign mappings, device-model ops, IRQ/eventfd wiring, and resource mapping. Integration is low-level userspace tooling; risk is high because structs directly mirror hypervisor-facing concepts and mix userspace pointers with domain IDs and PFN/MFN-like values.

## `sources/bpf-next/include/ufs/ufs.h`
Purpose: core UFS protocol/device definitions used by the kernel UFS stack, including query IDs, descriptor offsets, device info, and UPIU response structs. Important symbols are the large enum sets and `ufs_dev_info`; study notes: this is not UAPI, uses `static_assert` for wire-structure sizes, and depends on externally defined UPIU/regulator types.

## `sources/bpf-next/include/ufs/ufs_quirks.h`
Purpose: device-quirk catalog for matching UFS vendor/model pairs to workaround bitmasks. Integration is through `ufs_dev_quirk` tables and `ufshcd_fixup_dev_quirks()`; risk is behavioral complexity, since each bit toggles nontrivial recovery/timing/power-policy logic elsewhere.

## `sources/bpf-next/include/ufs/ufshcd.h`
Purpose: main internal host-controller driver interface for UFS, defining `ufs_hba`, request bookkeeping, power/link state, variant ops, scaling/gating data, stats, and many helper APIs. This is the central integration header across SCSI, PM, devfreq, crypto, MCQ, and UniPro; risk is extreme coupling, config-dependent layout, and many callback contracts that platform code must implement correctly.

## `sources/bpf-next/include/ufs/ufshci.h`
Purpose: register map, bit definitions, descriptor layouts, and crypto capability structures for the UFS Host Controller Interface. Key ABI-like content is packed request/queue descriptor layouts, register offsets, and bitfields/endian-sensitive header definitions; study this alongside `ufshcd.h` and `unipro.h`.

## `sources/bpf-next/include/ufs/unipro.h`
Purpose: UniPro/M-PHY attribute IDs, power-mode enums, gear/lane constants, and TX equalization definitions used by UFS link management. Integration role is DME attribute programming and EQ training; risk is magic-number density and subtle unit conversions/timing encodings.

## `sources/bpf-next/include/vdso/align.h`
Purpose: lightweight alignment helpers for vDSO code. It wraps constant/alignment macros from `vdso/const.h`; risk is the usual power-of-two requirement for `ALIGN*` and type-preserving pointer casts via `typeof`.

## `sources/bpf-next/include/vdso/auxclock.h`
Purpose: tiny helper exposing auxiliary clock resolution for vDSO code. Current implementation hardcodes `1ns`, so the integration role is placeholder/simple contract rather than policy logic.

## `sources/bpf-next/include/vdso/bits.h`
Purpose: minimal `BIT` and `BIT_ULL` helpers for vDSO builds. Dependency is `vdso/const.h`; risk is only shift-width misuse.

## `sources/bpf-next/include/vdso/cache.h`
Purpose: cacheline-size/alignment shims for vDSO code. It depends on `asm/cache.h` and defines `____cacheline_aligned` if missing; integration is mostly struct layout tuning.

## `sources/bpf-next/include/vdso/clocksource.h`
Purpose: vDSO clock-mode enum and architecture extension point. Integration hinges on `CONFIG_GENERIC_GETTIMEOFDAY` and optional `asm/vdso/clocksource.h`; `VDSO_CLOCKMODE_TIMENS` is a sentinel for time-namespace slow paths.

## `sources/bpf-next/include/vdso/const.h`
Purpose: vDSO-local wrappers for Linux constant macros (`UL`, `ULL`). This is simple glue, used by bit/alignment/page helpers.

## `sources/bpf-next/include/vdso/datapage.h`
Purpose: defines the vDSO VVAR data-page layout for time and RNG fast paths, plus assembler-side symbol plumbing. Important types are `vdso_timestamp`, `vdso_clock`, `vdso_time_data`, and exported hidden symbols; risk is very high layout sensitivity because user/kernel/arch code share this memory contract.

## `sources/bpf-next/include/vdso/getrandom.h`
Purpose: state layout and prototypes for vDSO `getrandom()`, including a ChaCha20 batch buffer and architecture hook. Key symbols are `vgetrandom_state` and `__arch_chacha20_blocks_nostack`; risk is security-sensitive state handling, especially reentrancy and fork/stack-leak considerations called out in comments.

## `sources/bpf-next/include/vdso/gettime.h`
Purpose: prototypes for exported vDSO time syscalls/wrappers across 32-bit and 64-bit ABIs. Integration is architecture-dependent symbol export; risk is signature split between `old_timespec32` and `__kernel_timespec`.

## `sources/bpf-next/include/vdso/helpers.h`
Purpose: inline seqlock-style helpers for safe vDSO datapage reads/writes, including special handling for time namespaces. This is concurrency-critical glue: `vdso_read_begin*`, `vdso_read_retry`, and `vdso_write_*` rely on barriers and exact sequencing.

## `sources/bpf-next/include/vdso/jiffies.h`
Purpose: derives `TICK_NSEC` from `HZ` for low-resolution vDSO time math. Very small integration surface; correctness depends on consistent `HZ`/time64 constants.

## `sources/bpf-next/include/vdso/ktime.h`
Purpose: exposes low-resolution clock granularity constants for vDSO users. It is a thin layer over `TICK_NSEC`.

## `sources/bpf-next/include/vdso/limits.h`
Purpose: libc-like integer limit macros for vDSO code without pulling standard headers. Integration is generic numeric support; risk is mostly type-width assumptions tied to kernel build model.

## `sources/bpf-next/include/vdso/math64.h`
Purpose: small 64-bit math helpers for vDSO code, with int128 and fallback implementations. Important symbols are `__iter_div_u64_rem()` and `mul_u64_u32_add_u64_shr()`; study both branches because overflow behavior and shift assumptions differ.

## `sources/bpf-next/include/vdso/page.h`
Purpose: page-size/mask constants for vDSO code derived from `CONFIG_PAGE_SHIFT`. Risk is explicit 32-bit vs 64-bit `PAGE_MASK` behavior, called out in comments.

## `sources/bpf-next/include/vdso/processor.h`
Purpose: arch hook include for processor-specific vDSO helpers. It intentionally carries almost no logic; integration is entirely through `asm/vdso/processor.h`.

## `sources/bpf-next/include/vdso/time.h`
Purpose: defines `struct timens_offset`, the per-clock namespace offset used by time-namespace VVAR pages. It is small but central to timens-aware fast/slow path calculations.

## `sources/bpf-next/include/vdso/time32.h`
Purpose: legacy 32-bit time structs used by compat/vDSO entry points. Integration is with non-64-bit or dual-built vDSO code; risk is year-2038 style truncation inherent to `s32` seconds.

## `sources/bpf-next/include/vdso/time64.h`
Purpose: shared time-unit constants (`NSEC_PER_SEC`, etc.) for vDSO math. This is foundational constant glue.

## `sources/bpf-next/include/vdso/unaligned.h`
Purpose: UB-safe unaligned load/store helpers implemented via `__builtin_memcpy`. Integration is generic; study the type gymnastics around `__unqual_scalar_typeof`, which avoid aliasing/const pitfalls.

## `sources/bpf-next/include/vdso/vsyscall.h`
Purpose: arch hook/prototypes for vDSO/vsyscall update coordination. Integration is through `asm/vdso/vsyscall.h` plus exported `vdso_update_begin/end()`.

## `sources/bpf-next/include/video/atmel_lcdc.h`
Purpose: register map, bitfields, and platform data for Atmel LCDC framebuffer drivers. Key pieces are `atmel_lcdfb_pdata` and the large register/bit macro set; risk is that this header assumes several external kernel types (`fb_monspecs`, `list_head`) and encodes hardware programming directly via macros.

## `sources/bpf-next/include/video/aty128.h`
Purpose: large register and bit-definition header for ATI Rage128 framebuffer/2D engine programming. Integration is direct MMIO register access and mode setup; study notes are hardware-era naming density and many magic offsets/ROP values with no type safety.

## `sources/bpf-next/include/video/broadsheetfb.h`
Purpose: command/register definitions and board-ops interface for the Broadsheet e-paper framebuffer driver. Important symbols are `broadsheetfb_par` and `broadsheet_board`; integration is explicit board callback wiring, so behavioral risk sits in platform-specific implementations rather than this header.

## `sources/bpf-next/include/video/cirrus.h`
Purpose: register index constants for Cirrus Logic VGA/framebuffer chips, including sequencer/CRT/graphics/blitter extensions. It is a pure hardware-definition header; risk is low abstraction and chipset-specific applicability despite comments noting partial reuse across models.

## `sources/bpf-next/include/video/cmdline.h`
Purpose: video command-line option lookup API, with fbdev compatibility shim gated by `CONFIG_FB_CORE`. Integration is minimal and read-only; `__video_get_options()` is explicitly marked compatibility-only.

## `sources/bpf-next/include/video/cvisionppc.h`
Purpose: board-specific definitions for the CyberVisionPPC Permedia2 framebuffer support. Key content is `cvppc_par`, board address constants, and bridge flag bits; integration depends on local `pm2fb.h`, so it is tightly scoped to that driver family.

## `sources/bpf-next/include/video/display_timing.h`
Purpose: generic display timing model: flags, ranged timing entries, per-mode timings, multi-mode collections, and a helper accessor. Integration is with panel/bridge/video-mode conversion code; risk is that each `timing_entry` is a range, so consumers must decide how to collapse min/typ/max into actual modes.

## `sources/bpf-next/include/video/edid.h`
Purpose: non-UAPI wrapper that simply re-exports the UAPI EDID definition. Integration role is to give in-kernel code a stable include path without duplicating the struct.
