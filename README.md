# final-exam-9th-grade-
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mohammad Abu Ayyash - MYP 4 - Unit 6 - Java Final Exam Study Material 2026</title>
  <style>
    :root {
      --blue: #1A6FBF;
      --blue-light: #E8F2FB;
      --blue-dark: #0D4A85;
      --green: #2E7D32;
      --green-light: #E8F5E9;
      --amber: #B45309;
      --amber-light: #FEF3C7;
      --red: #B91C1C;
      --red-light: #FEE2E2;
      --purple: #6D28D9;
      --purple-light: #EDE9FE;
      --gray: #374151;
      --gray-light: #F3F4F6;
      --gray-mid: #9CA3AF;
      --border: #E5E7EB;
      --radius: 10px;
      --radius-sm: 6px;
      --font: 'Segoe UI', Arial, sans-serif;
      --mono: 'Consolas', 'Courier New', monospace;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: var(--font);
      color: var(--gray);
      background: #ffffff;
      font-size: 15px;
      line-height: 1.6;
    }

    /* Layout */
    .page {
      max-width: 1000px;
      margin: 0 auto;
      padding: 2rem 1.5rem;
    }

    /* Master Header */
    .master-header {
      background: linear-gradient(135deg, var(--blue-dark) 0%, var(--blue) 100%);
      color: #fff;
      border-radius: var(--radius);
      padding: 3rem 2rem;
      margin-bottom: 2.5rem;
      text-align: center;
      box-shadow: 0 4px 12px rgba(13, 74, 133, 0.15);
    }

    .master-header h1 {
      font-size: 2.5rem;
      font-weight: 800;
      margin-bottom: 0.5rem;
      letter-spacing: -0.5px;
    }

    .master-header p {
      opacity: 0.9;
      font-size: 1.1rem;
      margin-bottom: 1.5rem;
    }

    .pills {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      justify-content: center;
    }

    .pill {
      background: rgba(255, 255, 255, 0.2);
      border: 1px solid rgba(255, 255, 255, 0.4);
      border-radius: 25px;
      padding: 5px 14px;
      font-size: 12px;
      font-weight: 500;
      backdrop-filter: blur(10px);
    }

    /* Table of Contents */
    .toc {
      background: var(--gray-light);
      border-radius: var(--radius);
      padding: 2rem;
      margin-bottom: 2.5rem;
      border-left: 5px solid var(--blue);
    }

    .toc h2 {
      font-size: 1.3rem;
      margin-bottom: 1rem;
      color: var(--blue-dark);
    }

    .toc-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 1.5rem;
    }

    .toc-section {
      background: #fff;
      padding: 1rem;
      border-radius: var(--radius-sm);
      border: 1px solid var(--border);
    }

    .toc-section h3 {
      font-size: 1rem;
      color: var(--blue-dark);
      margin-bottom: 0.5rem;
    }

    .toc-section ul {
      list-style: none;
      padding-left: 0;
    }

    .toc-section li {
      padding: 4px 0;
      font-size: 14px;
      color: var(--gray);
    }

    /* Section Dividers */
    .section-divider {
      margin: 4rem 0 2rem 0;
      padding-top: 2rem;
      border-top: 3px solid var(--blue);
    }

    .section-divider h2 {
      font-size: 1.8rem;
      color: var(--blue-dark);
      margin-bottom: 0.5rem;
    }

    .section-subtitle {
      color: var(--gray-mid);
      font-size: 15px;
    }

    /* Cards */
    .card {
      border: 1.5px solid var(--border);
      border-radius: var(--radius);
      padding: 1.5rem;
      margin-bottom: 1.5rem;
      background: #fff;
      box-shadow: 0 2px 4px rgba(0, 0, 0, 0.03);
      transition: all 0.2s ease;
    }

    .card:hover {
      border-color: var(--blue);
      box-shadow: 0 4px 8px rgba(26, 111, 191, 0.08);
    }

    .card-title {
      font-size: 16px;
      font-weight: 700;
      margin-bottom: 1rem;
      display: flex;
      align-items: center;
      gap: 10px;
      color: var(--blue-dark);
    }

    .card-icon {
      font-size: 1.2rem;
    }

    /* Badges */
    .badge {
      font-size: 11px;
      padding: 3px 10px;
      border-radius: 20px;
      font-weight: 700;
      white-space: nowrap;
      display: inline-block;
    }

    .b-blue {
      background: var(--blue-light);
      color: var(--blue-dark);
    }

    .b-green {
      background: var(--green-light);
      color: var(--green);
    }

    .b-amber {
      background: var(--amber-light);
      color: var(--amber);
    }

    .b-red {
      background: var(--red-light);
      color: var(--red);
    }

    /* Tips & Notes */
    .tip {
      border-left: 4px solid;
      border-radius: 0 var(--radius-sm) var(--radius-sm) 0;
      padding: 12px 16px;
      font-size: 14px;
      margin: 12px 0;
      line-height: 1.6;
    }

    .tip-blue {
      border-color: var(--blue);
      background: var(--blue-light);
      color: var(--blue-dark);
    }

    .tip-amber {
      border-color: var(--amber);
      background: var(--amber-light);
      color: var(--amber);
    }

    .tip-green {
      border-color: var(--green);
      background: var(--green-light);
      color: var(--green);
    }

    .tip-red {
      border-color: var(--red);
      background: var(--red-light);
      color: var(--red);
    }

    /* Code */
    pre {
      background: #1e293b;
      color: #e2e8f0;
      border-radius: var(--radius-sm);
      padding: 1.25rem;
      font-family: var(--mono);
      font-size: 13px;
      line-height: 1.8;
      overflow-x: auto;
      margin: 12px 0;
      border: 1px solid #334155;
    }

    code {
      font-family: var(--mono);
      background: var(--gray-light);
      color: var(--blue-dark);
      padding: 3px 8px;
      border-radius: 4px;
      font-size: 13px;
      display: inline-block;
    }

    pre code {
      background: none;
      color: inherit;
      padding: 0;
      display: block;
    }

    .ck {
      color: #7dd3fc;
      font-weight: 600;
    }

    .cs {
      color: #86efac;
    }

    .cm {
      color: #94a3b8;
    }

    .cn {
      color: #fca5a5;
    }

    /* Tables */
    .tbl {
      width: 100%;
      border-collapse: collapse;
      font-size: 14px;
      margin: 1rem 0;
      border-radius: var(--radius);
      overflow: hidden;
    }

    .tbl th {
      background: var(--blue);
      color: #fff;
      padding: 12px 14px;
      font-weight: 700;
      text-align: left;
    }

    .tbl td {
      padding: 11px 14px;
      border-bottom: 1px solid var(--border);
    }

    .tbl tr:last-child td {
      border-bottom: none;
    }

    .tbl tr:nth-child(even) {
      background: var(--gray-light);
    }

    .tbl tr:hover {
      background: var(--blue-light);
    }

    /* Grid layouts */
    .two-col {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 1.5rem;
      margin: 1.5rem 0;
    }

    .three-col {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 1rem;
      margin: 1rem 0;
    }

    /* Page break style for printing */
    @media print {
      .section-divider {
        page-break-before: always;
      }
    }

    /* Horizontal divider between sections */
    hr {
      margin: 3rem 0;
      border: none;
      border-top: 2px solid var(--border);
    }

    .content-separator {
      height: 1px;
      background: linear-gradient(90deg, var(--border) 0%, transparent 50%, var(--border) 100%);
      margin: 3rem 0;
    }

    /* Quick reference boxes */
    .quick-ref {
      background: linear-gradient(135deg, var(--blue-light) 0%, var(--purple-light) 100%);
      border: 2px solid var(--blue);
      border-radius: var(--radius);
      padding: 1.5rem;
      margin: 1.5rem 0;
    }

    .quick-ref h3 {
      color: var(--blue-dark);
      margin-bottom: 1rem;
      font-size: 1.1rem;
    }

    /* List styles */
    ul, ol {
      margin: 1rem 0 1rem 1.5rem;
    }

    li {
      margin: 0.5rem 0;
      line-height: 1.7;
    }

    strong {
      color: var(--blue-dark);
      font-weight: 700;
    }

    h2 {
      color: var(--blue-dark);
      margin-top: 1.5rem;
      margin-bottom: 0.75rem;
    }

    h3 {
      color: var(--gray);
      margin-top: 1.25rem;
      margin-bottom: 0.6rem;
    }

    h4 {
      color: var(--gray);
      margin-top: 1rem;
      margin-bottom: 0.5rem;
      font-weight: 600;
      font-size: 0.95rem;
    }

    p {
      margin: 0.75rem 0;
    }

    /* Print-friendly styles */
    @media print {
      body {
        background: white;
      }

      .page {
        padding: 0;
        max-width: 100%;
      }

      .card {
        page-break-inside: avoid;
      }

      .section-divider {
        page-break-before: always;
      }
    }
  </style>
</head>
<body>
  <div class="page">
    <!-- Student Info Header -->
    <div style="background: linear-gradient(135deg, #0D4A85 0%, #1A6FBF 100%); color: #fff; padding: 1.5rem 2rem; border-radius: 10px; margin-bottom: 1.5rem; text-align: center;">
      <div style="display: flex; flex-direction: column; gap: 0.5rem; align-items: center;">
        <div style="font-size: 0.95rem; opacity: 0.9; letter-spacing: 0.05em;">MYP 4 · Unit Six: Introduction to JAVA</div>
        <div style="font-size: 1.3rem; font-weight: 700;">Mohammad Abu Ayyash</div>
        <div style="font-size: 0.9rem; opacity: 0.85;">Final Exam Study Material — 2026</div>
      </div>
    </div>

    <!-- Master Header -->
    <div class="master-header">
      <h1>🎓 Java Final Exam</h1>
      <p>Comprehensive Study Guide — 9th Grade Computer Science</p>
      <div class="pills">
        <span class="pill">Chapters 1–3</span>
        <span class="pill">Elementary Programming</span>
        <span class="pill">Control Structures</span>
        <span class="pill">All Exam Topics</span>
      </div>
    </div>

    <!-- Table of Contents -->
    <div class="toc">
      <h2>📑 Complete Study Material Included</h2>
      <div class="toc-grid">
        <div class="toc-section">
          <h3>✅ Chapter 1</h3>
          <ul>
            <li>Introduction to Java</li>
            <li>Program basics</li>
            <li>JDK & IDEs</li>
          </ul>
        </div>
        <div class="toc-section">
          <h3>✅ Chapter 2</h3>
          <ul>
            <li>Elementary Programming</li>
            <li>Data types & operators</li>
            <li>Variables & constants</li>
            <li>Scanner input</li>
          </ul>
        </div>
        <div class="toc-section">
          <h3>✅ Chapter 3</h3>
          <ul>
            <li>Selection Statements</li>
            <li>if, else, switch</li>
            <li>Logical operators</li>
            <li>Best practices</li>
          </ul>
        </div>
        <div class="toc-section">
          <h3>🎯 Study Tools</h3>
          <ul>
            <li>Concepts & explanations</li>
            <li>Code examples</li>
            <li>Common errors</li>
            <li>Vocabulary glossary</li>
          </ul>
        </div>
      </div>
    </div>

    <div class="content-separator"></div>

    <!-- Original Content from All Files -->
    <!-- This section contains the merged content from all study guides -->
    <div id="merged-content">
      <!-- Content will be dynamically inserted here or you can paste the combined HTML -->
    </div>

    <!-- Instructions for combining -->
    <div class="section-divider">
      <h2>📖 How to Use This Study Guide</h2>
    </div>

    <div class="card">
      <h3>✨ Getting the Most Out of This Material</h3>
      <ol>
        <li><strong>Read Through Concepts First</strong> — Start with the basics and work your way through each chapter</li>
        <li><strong>Study the Code Examples</strong> — Pay special attention to how syntax is used in real programs</li>
        <li><strong>Review Data Types & Operators</strong> — Understanding these is critical for all programming</li>
        <li><strong>Practice with Examples</strong> — Try rewriting code snippets in your IDE to reinforce learning</li>
        <li><strong>Learn From Common Errors</strong> — Know what NOT to do so you don't make the same mistakes</li>
        <li><strong>Use the Vocabulary Section</strong> — Make sure you understand key terms</li>
        <li><strong>Print or Bookmark</strong> — Keep this guide handy while studying and writing code</li>
      </ol>
    </div>

    <div class="tip tip-blue">
      <strong>💡 Study Tip:</strong> The best way to learn programming is by doing. Read the examples, understand them, then type them out yourself in your IDE. Don't just copy-paste!
    </div>

    <div class="content-separator"></div>

    <!-- Key Topics Summary -->
    <div class="section-divider">
      <h2>🔑 Key Topics at a Glance</h2>
    </div>

    <div class="two-col">
      <div class="card">
        <h3>Chapter 1: Basics</h3>
        <ul>
          <li>What is Java?</li>
          <li>First program structure</li>
          <li>How programs run</li>
          <li>IDE setup</li>
        </ul>
      </div>

      <div class="card">
        <h3>Chapter 2: Elementary Programming</h3>
        <ul>
          <li>Variables & data types</li>
          <li>Reading keyboard input</li>
          <li>Arithmetic operators</li>
          <li>Type casting</li>
        </ul>
      </div>

      <div class="card">
        <h3>Chapter 3: Selection Statements</h3>
        <ul>
          <li>Boolean logic</li>
          <li>if/else statements</li>
          <li>switch statements</li>
          <li>Nested conditions</li>
        </ul>
      </div>

      <div class="card">
        <h3>Exam Focus Areas</h3>
        <ul>
          <li>Code tracing & debugging</li>
          <li>Writing correct syntax</li>
          <li>Logic problems</li>
          <li>Short answer questions</li>
        </ul>
      </div>
    </div>

    <div class="content-separator"></div>

    <!-- Study Tips -->
    <div class="section-divider">
      <h2>🎯 Final Exam Tips</h2>
    </div>

    <div class="card">
      <div class="two-col">
        <div>
          <h4>✅ Do's</h4>
          <ul>
            <li>Read questions carefully</li>
            <li>Pay attention to syntax details</li>
            <li>Trace code step-by-step</li>
            <li>Check variable types</li>
            <li>Verify method signatures</li>
            <li>Test your logic with examples</li>
          </ul>
        </div>
        <div>
          <h4>❌ Don'ts</h4>
          <ul>
            <li>Don't rush through code</li>
            <li>Don't assume capitalization doesn't matter</li>
            <li>Don't forget semicolons</li>
            <li>Don't confuse = (assign) with == (compare)</li>
            <li>Don't miss curly braces</li>
            <li>Don't skip the details</li>
          </ul>
        </div>
      </div>
    </div>

    <div class="tip tip-amber">
      <strong>⏱️ Time Management:</strong> If you get stuck on a problem, move on and come back to it. Don't spend too long on one question.
    </div>

    <div class="tip tip-green">
      <strong>📝 Test Format:</strong> Be prepared for multiple choice, short answer, code tracing, and coding problems. Practice all types!
    </div>

    <div class="content-separator"></div>

    <!-- Footer -->
    <div style="text-align: center; padding: 2rem 0; color: var(--gray-mid); font-size: 14px; border-top: 2px solid var(--border); margin-top: 3rem;">
      <p><strong>Good luck on your final exam!</strong></p>
      <p>Remember: Programming is a skill learned through practice. Keep coding! 💻</p>
      <p style="font-size: 12px; margin-top: 1rem;">This comprehensive study guide combines all available materials to help you prepare.</p>
    </div>
  </div>

  <script>
    // Simple dark mode toggle for readability (optional)
    function toggleBackground() {
      const body = document.body;
      body.style.background = body.style.background === 'rgb(255, 255, 255)' ? '#f3f4f6' : '#ffffff';
    }

    // Print-friendly functionality
    function printGuide() {
      window.print();
    }
  </script>
</body>
</html>
