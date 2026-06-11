# Research: sources/bpf-next/tools/testing/selftests/nci/nci_dev.c

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/nci/nci_dev.c`
End-to-end kselftest for Linux NFC/NCI userspace interfaces against `/dev/virtual_nci` and generic netlink. Key pieces are the raw NCI byte-sequence fixtures, netlink helpers (`create_nl_socket`, `send_cmd_mt_nla`, `get_family_id`, `send_cmd_with_idx`), the `FIXTURE(NCI)` with NCI 1.0 vs 2.0 variants, and thread routines that emulate device-side NCI responses during `DEV_UP`, polling, activation, tag reads, and `DEV_DOWN`. Dependencies are kernel headers (`linux/nfc.h`, `linux/genetlink.h`), kselftest harness, generic-netlink control family, AF_NFC raw sockets, and the virtual driver node. Integration role is strong: it validates that netlink control paths, AF_NFC socket behavior, and NCI protocol framing line up across init/deinit, target discovery, ISO14443 tag activation, and T4T reads. Risks/study notes: parsing of nested netlink attrs is manual and brittle, tests assume exact byte ordering and synchronous behavior from the virtual device, and coverage is heavily protocol-scripted rather than fuzzed.
