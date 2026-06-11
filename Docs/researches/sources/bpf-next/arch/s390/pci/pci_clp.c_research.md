# Research: sources/bpf-next/arch/s390/pci/pci_clp.c

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/s390/pci/pci_clp.c`
Implements CLP-based discovery/control for zPCI functions and exposes a `/dev/clp` misc interface for selected CLP commands. Important symbols are low-level `clp_req()/clp_get_ilp()`, function queries `clp_query_pci_fn()/clp_query_pci_fngrp()`, state transitions via `clp_set_pci_fn()` and wrappers `clp_enable_fh()/clp_disable_fh()`, list/search helpers for function handles, and ioctl dispatch in `clp_misc_ioctl()`; dependencies include s390 inline assembly, CLP request/response structs from UAPI/asm headers, and zPCI device management helpers such as `zpci_create_device()`. It integrates as the firmware-facing discovery/control plane for the rest of the zPCI stack; risks are strict request layout validation, retry/error-code handling, and the user ioctl path copying full pages in and out. Study note: separate “platform internal CLP usage” from “generic misc ioctl forwarding” when reading it.
