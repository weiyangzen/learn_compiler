# Research: sources/bpf-next/include/uapi/linux/nilfs2_ondisk.h

Source group: `group-003877-5d620d859ffb`
Grouped report: `Docs/researches/groups/group-003877-5d620d859ffb_research.md`

## `sources/bpf-next/include/uapi/linux/nilfs2_ondisk.h`
Purpose: NILFS2 on-disk format header defining persistent structures, constants, layout offsets, feature bits, and endian-aware helpers. This is binary-format critical rather than merely control-plane UAPI.

Important symbols/configuration:
- Includes `<linux/types.h>`, `<linux/magic.h>`, `<asm/byteorder.h>` for typed little-endian fields and conversion helpers.
- Core on-disk structs:
  - `nilfs_inode`, `nilfs_super_root`, `nilfs_super_block`.
  - Directory format: `nilfs_dir_entry`.
  - Log/segment structures: `nilfs_finfo`, `nilfs_binfo_v`, `nilfs_binfo_dat`, `nilfs_segment_summary`.
  - Metadata file structures: `nilfs_dat_entry`, `nilfs_checkpoint`, `nilfs_cpfile_header`, `nilfs_segment_usage`, `nilfs_sufile_header`.
- Layout/offset macros:
  - `NILFS_SR_*_OFFSET`, `NILFS_SR_BYTES`, `NILFS_SB_BYTES`, `NILFS_SB_OFFSET_BYTES`, `NILFS_SB2_OFFSET_BYTES(devsize)`.
  - `NILFS_CPFILE_FIRST_CHECKPOINT_OFFSET`, `NILFS_SUFILE_FIRST_SEGMENT_USAGE_OFFSET`.
- Filesystem constants:
  - Revision bounds: `NILFS_CURRENT_REV`, `NILFS_MIN_SUPP_REV`.
  - Feature support masks: `NILFS_FEATURE_COMPAT_*`, `NILFS_FEATURE_*_SUPP`.
  - Reserved inode numbers: `NILFS_ROOT_INO`, `NILFS_DAT_INO`, `NILFS_CPFILE_INO`, etc.
  - Segment/block limits and mount-state flags.
- Inline endian-safe flag helpers:
  - `NILFS_CHECKPOINT_FNS(...)`, `NILFS_SEGMENT_USAGE_FNS(...)`.
  - `nilfs_segment_usage_set_clean()` zeroes all tracked fields.

Dependencies:
- Endianness conversion macros are central: persistent structs use `__le*` fields and helpers wrap read-modify-write safely.
- `__kernel_nonstring` annotation on `s_volume_name` is ABI-significant for fortify/static analysis but not format changes.

Integration role:
- Shared contract between kernel NILFS2 implementation, fsck/newfs-style tools, dump/analyzer utilities, and any userspace parsing raw images.
- Defines exact disk layout, CRC-covered byte regions, magic values, inode numbering, and segment log format.

Risks:
- Offset and size macros use null-pointer member address arithmetic; standard kernel pattern, but any structure reordering/padding changes are format-breaking.
- Disk structs are little-endian; direct host-endian access without `__le32_to_cpu`/`__cpu_to_le32` is incorrect.
- Comments explicitly warn not to move `cp_ifile_inode`; format compatibility depends on byte offsets.
- `NILFS_DIR_REC_LEN` and record length math are easy corruption points for directory tooling.
- Feature-bit support macros show the kernel only advertises one RO-compatible feature here; unknown incompatible bits must block mounts.

Study notes:
- This file mixes three classes of data: superblock/global format, log/segment records, and metadata file entries.
- The inline helpers are good indicators of which flags are mutable on disk and how to handle them safely.
- `NILFS_ROOT_METADATA_FILE(ino)` is a key semantic distinction: DAT/cpfile/sufile bypass normal version retention rules.
