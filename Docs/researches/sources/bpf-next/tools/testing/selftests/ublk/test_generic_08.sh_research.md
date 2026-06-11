# Research: sources/bpf-next/tools/testing/selftests/ublk/test_generic_08.sh

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/test_generic_08.sh`
Purpose: tests `UBLK_F_AUTO_BUF_REG` on loop and stripe targets with mkfs/mount success as the acceptance criterion. Important symbols: `_have_feature "AUTO_BUF_REG"`, `--auto_zc`, and two target instantiations. Integration role: verifies the server-side auto-registration path beyond the null target. Risk: functional coverage is broad but shallow; it does not directly assert buffer registration behavior.
