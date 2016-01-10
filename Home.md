This code generator creates source code from state transition rules. Rule syntax is fairly simple:

    declare state (a, b, c) s

    trigger toggle when s(a => b) or s(b => c) or s(c => a)
      call toggled

    guard enter when s(b)
      call entered

This utility is part of the [Cube256](https://cube256.com) project.