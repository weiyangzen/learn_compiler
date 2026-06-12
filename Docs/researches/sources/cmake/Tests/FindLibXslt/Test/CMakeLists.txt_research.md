# Research: sources/cmake/Tests/FindLibXslt/Test/CMakeLists.txt

## Purpose
This file locates Iconv, LibXml2, LibXslt and wires the result into the test build; defines build targets such as libxslt_tgt, libxslt_var, libexslt_tgt, libexslt_var.

## Important APIs/Data Structures
- CMake commands: cmake_minimum_required, project, include, find_package, add_definitions, add_executable, if, target_link_libraries, endif, add_test.
- Imported targets or namespaces referenced: Iconv::Iconv, LibXml2::LibXml2, LibXslt::LibXslt, LibXslt::LibExslt, LibXslt::xsltproc.
- Key CMake variables: LibXslt_VERSION, Iconv_INCLUDE_DIRS, Iconv_LIBRARIES, LIBXML2_INCLUDE_DIRS, LIBXSLT_INCLUDE_DIR, LIBXML2_LIBRARIES, LIBXSLT_LIBRARIES, LIBXSLT_EXSLT_INCLUDE_DIR, LIBXSLT_EXSLT_LIBRARIES, LIBXSLT_XSLTPROC_EXECUTABLE.
- Source/config inputs mentioned directly: libxslt.c, libexslt.c.

## Control Flow
- Starts by declaring the `TestFindLibXslt C` project context.
- Enables CTest integration so the targets can be exercised as tests.
- Runs `find_package` for Iconv, LibXml2, LibXslt before consumers are declared.
- Creates targets in sequence: libxslt_tgt, libxslt_var, libexslt_tgt, libexslt_var.
- Registers test entry points: libxslt_tgt, libxslt_var, libexslt_tgt, libexslt_var, xsltproc_tgt, xsltproc_var.

## Dependencies
- External package discovery depends on: Iconv, LibXml2, LibXslt.
- Linked/imported targets include: Iconv::Iconv, LibXml2::LibXml2, LibXslt::LibXslt, LibXslt::LibExslt, LibXslt::xsltproc.
- Local file dependencies referenced from this script: libxslt.c, libexslt.c.
- CTest is part of the build flow for running the resulting checks.

## Integration Points
- Sits inside a leaf test directory and is invoked by a parent `ctest --build-and-test` wrapper or by the test driver directly.
- CTest consumes the registered tests (`libxslt_tgt` and peers) as the observable pass/fail integration point.
- Adjacent source files are built into `libxslt_tgt` or sibling targets defined here.

## Risks
- Behavior is environment-sensitive because package discovery depends on installed SDKs, library layouts, and toolchain search paths.

## Test/Build Signals
- Configured under project declaration `TestFindLibXslt C`.
- Test registrations present: libxslt_tgt, libxslt_var, libexslt_tgt, libexslt_var, xsltproc_tgt, xsltproc_var.
- Build targets declared: libxslt_tgt, libxslt_var, libexslt_tgt, libexslt_var.
- Positive configuration requires `find_package` to resolve Iconv, LibXml2, LibXslt.
