# Research: sources/bcc/SPECS/bcc.spec

## Purpose
Primary RPM packaging recipe for BCC binaries, libraries, examples, and language bindings.

## Important APIs/Data Structures
Packaging sections: `%description, %prep, %build, %install, %package -n libbcc, %description -n libbcc, %package -n python-bcc, %description -n python-bcc, %package -n bcc-lua, %description -n bcc-lua, %package -n libbcc-examples, %description -n libbcc-examples`.

## Control Flow
No runtime control flow; the file is interpreted by humans or packaging/build tools according to its format.

## Dependencies
BCC/libbcc, kernel eBPF support, debugfs/tracefs, and sufficient privileges; LuaJIT and BCC Lua bindings; Clang/LLVM libraries and headers; libelf development package; libdebuginfod

## Integration Points
Integrated by path convention in the BCC source tree.

## Risks
requires root or elevated capabilities and kernel/BCC feature compatibility.

## Test/Build Signals
validated by consumers reading this file as part of build, package, or example execution.
