# Research: sources/bpf-next/tools/testing/selftests/net/lib/py/ynl.py

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/lib/py/ynl.py`
Lazy import wrapper for YAML netlink (`ynl`) support: detects whether tests run from an installed selftests tree or from the kernel source tree, adjusts `sys.path`, imports the proper `YnlFamily` implementation, and defines thin family-specific wrappers bound to concrete spec YAML files. Dependencies are repository/install layout and the external Python YNL library tree under `tools/net/ynl`; integration is giving net tests a stable import path for rtnetlink/ethtool/devlink/netdev families. Risks: import-path fragility and unconditional process exit with skip semantics if the module is unavailable. Study note: wrapper classes disable JSON-schema validation (`schema=''`) for speed.
