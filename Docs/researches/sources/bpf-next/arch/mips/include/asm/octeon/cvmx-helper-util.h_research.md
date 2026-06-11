# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-helper-util.h

Source group: `group-000777-3101321630d7`
Grouped report: `Docs/researches/groups/group-000777-3101321630d7_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-helper-util.h`
- Purpose: miscellaneous helper utilities spanning interface-mode formatting, RED setup, version reporting, GMX common setup, IPD/PKO port mapping, and packet-buffer cleanup.
- Important symbols: externs `cvmx_helper_interface_mode_to_string`, `cvmx_helper_setup_red`, `cvmx_helper_get_version`, `__cvmx_helper_setup_gmx`, `cvmx_helper_get_ipd_port`, `cvmx_helper_get_interface_num`, `cvmx_helper_get_interface_index_num`; inlines `get_first_ipd_port`, `get_last_ipd_port`, and `cvmx_helper_free_packet_data`.
- Core logic: `cvmx_helper_free_packet_data()` walks chained packet buffers from a `cvmx_wqe`, handles the special `IPD_CTL_STATUS[NO_WPTR]` case where the WQE resides in the first packet buffer, follows next-buffer pointers from metadata stored immediately before buffer payload, and returns buffers through `cvmx_fpa_free`.
- Dependencies/integration: relies on `struct cvmx_wqe`, `union cvmx_buf_ptr`, `cvmx_phys_to_ptr`, `cvmx_ptr_to_phys`, and FPA APIs; this is the generic utility layer supporting higher-level packet processing.
- Risks/study notes: buffer reclamation logic assumes exact Octeon packet buffer layout and backpointer encoding in cache lines; wrong assumptions about `work->word2.s.bufs` or `packet_ptr` would free the wrong memory.
