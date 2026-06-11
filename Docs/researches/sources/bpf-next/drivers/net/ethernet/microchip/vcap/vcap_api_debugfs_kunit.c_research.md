# Research: sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_api_debugfs_kunit.c

Source group: `group-002596-b550f79cd70d`
Grouped report: `Docs/researches/groups/group-002596-b550f79cd70d_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/vcap/vcap_api_debugfs_kunit.c`
- Purpose: KUnit coverage for debugfs-facing helpers and raw keyset discovery.
- Important symbols: mock `vcap_operations` callbacks emulate cache read/write/update behavior, including mask inversion on entry reads/writes; tests exercise `vcap_addr_keysets()`, `vcap_show_admin_raw()`, `vcap_show_admin_info()`, and full decoded rule printing through `vcap_show_admin()`.
- Dependencies: includes `vcap_model_kunit.h` for synthetic VCAP models and links against private debugfs helpers by compiling in the same translation unit style as the main code.
- Integration role: acts as executable documentation for expected textual output and for the contract between stream contents and debugfs formatting.
- Risks: coverage is mostly golden-output oriented and only samples a few keysets/actionsets; failures in special formatting branches outside the covered fields would not be caught here.
- Study notes: the expected strings in `test_admin_expect` are useful reference data for how encoded streams map back to readable keys/actions, especially MAC, IPv4/IPv6, and multiword action values.
