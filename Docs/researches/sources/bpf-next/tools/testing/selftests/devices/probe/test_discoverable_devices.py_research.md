# Research: sources/bpf-next/tools/testing/selftests/devices/probe/test_discoverable_devices.py

Source group: `group-004609-a980924a4f5d`
Grouped report: `Docs/researches/groups/group-004609-a980924a4f5d_research.md`

## `sources/bpf-next/tools/testing/selftests/devices/probe/test_discoverable_devices.py`
Purpose: discover USB/PCI controllers in sysfs, select a matching board YAML from DT compatible or DMI IDs, then recursively verify each expected device exists and has a bound driver. Important symbols: controller discovery (`find_pci_controller_dirs`, `find_usb_controller_dirs`), sysfs metadata readers (`get_dt_mmio`, `get_of_fullname`, `get_acpi_uid`, `get_usb_version`, `get_usb_busnum`), recursive matcher (`parse_device_tree_node`), and synthetic `meta.pathname` generation for stable test names. Risk/study note: `get_dt_mmio()` / `get_of_fullname()` use broad `except:` and keep walking parents forever if metadata never appears; the script is also tightly coupled to sysfs naming and `ip -d`/ACPI/DT conventions.
