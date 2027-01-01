## General Notes

How to test a figure, map, chart, and other complex graphics

## Condensed

### #a11y - Web Accessibility Acceptance Criteria

How to test a figure, map, chart, and other complex graphics

1. Test keyboard only, then screen reader + keyboard actions

   - Arrow-keys: Browse to content

   - Tab: Interactive figure controls are focusable

   - Enter: Activates controls

   - Spacebar: Activates controls


2. Test mobile screenreader gestures

   - Swipe: Focus visibly moves to each control

   - Doubletap: Activates the control

3. Listen to screenreader output on all devices

   - Name: Content is described by a heading, alt text or named on focus

   - Role: It identifies as a common HTML element (image, list, table)

   - Group: It typically contains the name and primary navigation of the website

Full information: [https://www.magentaa11y.com/web-criteria/component/complex-graphics](https://www.magentaa11y.com/web-criteria/component/complex-graphics)

## Gherkin

### #a11y - Web Accessibility Acceptance Criteria

How to test a figure, map, chart, and other complex graphics

GIVEN THAT I am on a page with a header landmark

1. Keyboard for mobile & desktop

   - WHEN I use the arrow key to browse to a figure I SEE the figure comes into view
   
   - THEN when I use the tab key to move focus to figure controls (toggle, show/hide, etc) I SEE the control is in focus  

   - THEN when I use the spacebar or enter key I SEE the intended action occurs    

2. Desktop screenreader

   - WHEN I use a desktop screenreader (NVDA, JAWS, VoiceOver) AND I use the arrow key to browse to a figure

     - Content is described by a heading, alt text or named on focus

     - I HEAR It identifies as a common HTML element (image, list, table)

     - I HEAR An alternative method of consumption or interaction is available

   - THEN when I use the tab key to move focus to figure controls (toggle, show/hide, etc) I HEAR the control is in focus

   - THEN when I use the spacebar or enter key I HEAR the intended action occurs


3. Mobile screenreader

   - WHEN I use a mobile screenreader (Talkback, VoiceOver) AND

     - I HEAR Content is described by a heading, alt text or named on focus

     - II HEAR It identifies as a common HTML element (image, list, table)

     - I HEAR An alternative method of consumption or interaction is available


Full information: [https://www.magentaa11y.com/web-criteria/component/complex-graphics](https://www.magentaa11y.com/web-criteria/component/complex-graphics)

## Code examples

### Consider making simple charts from semantic markup

<pre><code class="hljs language-html" data-lang="html"><span class="hljs-tag">&lt;<span class="hljs-name">dl</span> <span class="hljs-attr">class=</span><span class="hljs-string">"bar-chart"</span>&gt;</span>
  <span class="hljs-tag">&lt;<span class="hljs-name">dt</span>&gt;</span>Monthly usage<span class="hljs-tag">&lt;<span class="hljs-name">/dt</span>&gt;</span>
    <span class="hljs-tag">&lt;<span class="hljs-name">dd</span> <span class="hljs-attr">class=</span><span class="hljs-string">"percentage-57"</span>&gt;</span>
      <span class="hljs-tag">&lt;<span class="hljs-name">span </span><span class="hljs-attr">class=</span><span class="hljs-string">"date"</span>&gt;</span>March<span class="hljs-tag">&lt;<span class="hljs-name">/span</span>&gt;</span>
      <span class="hljs-tag">&lt;<span class="hljs-name">span</span> <span class="hljs-attr">class=</span><span class="hljs-string">"value"<span><span class="hljs-tag">&gt;</span>57%<span class="hljs-tag">&lt;<span class="hljs-name">/span</span>&gt;</span>
          <span class="hljs-tag">&lt;<span class="hljs-name">/dd</span>&gt;</span>
         <span class="hljs-tag">&lt;<span class="hljs-name">dd</span> <span class="hljs-attr">class=</span><span class="hljs-string">"percentage-42"</span>&gt;</span>
             <span class="hljs-tag">&lt;<span class="hljs-name">span</span> <span class="hljs-attr">class=</span><span class="hljs-string">"date"</span>&gt;</span>April<span class="hljs-tag">&lt;<span class="hljs-name">/span</span>&gt;</span>
            <span class="hljs-tag">&lt;<span class="hljs-name">span</span> <span class="hljs-attr">class=</span><span class="hljs-string">"value"</span>&gt;</span>42%<span class="hljs-tag">&lt;<span class="hljs-name">/span</span>&gt;</span>
  <span class="hljs-tag">&lt;<span class="hljs-name">/dd</span>&gt;</span>
  <span class="hljs-tag">&lt;<span class="hljs-name">dd</span> <span class="hljs-attr">class=</span><span class="hljs-string">"percentage-91"</span>&gt;</span>
           <span class="hljs-tag">&lt;<span class="hljs-name">span</span> <span class="hljs-attr">class=</span><span class="hljs-string">"date"</span>&gt;</span>May<span class="hljs-tag">&lt;<span class="hljs-name">/span</span>&gt;</span>
          <span class="hljs-tag">&lt;<span class="hljs-name">span</span> <span class="hljs-attr">class=</span><span class="hljs-string">"value"</span>&gt;</span>91%<span class="hljs-tag">&lt;<span class="hljs-name">/span</span>&gt;</span>
  <span class="hljs-tag">&lt;<span class="hljs-name">/dd</span>&gt;</span>
<span class="hljs-tag">&lt;<span class="hljs-name">/dl</span>&gt;</span></span></code></pre>

<example>
<dl class="bar-chart">
  <dt>Monthly usage</dt>
  <dd class="percentage-57">
    <span class="date">March</span>
    <span class="value">57%</span>
  </dd>
  <dd class="percentage-42">
    <span class="date">April</span>
    <span class="value">42%</span>
  </dd>
  <dd class="percentage-91">
    <span class="date">May</span>
    <span class="value">91%</span>
  </dd>
</dl>
</example>

### Provide alternative ways to consume visual content

<p>If there is one primary message for an chart that is displayed as an image file, describe it in the alt attribute.</p>

<pre><code class="hljs language-html" data-lang="html">
<figure class="hljs-tag"><span class="hljs-tag">&lt;<span class="hljs-name">img</span> <span class="hljs-attr">src=</span><span class="hljs-string">"monthly-usage-chart.jpg"</span><span class="hljs-attr"> alt=</span><span class="hljs-string">"Usage shows a large jump in May to 91%"</span>&gt;</span></span></figure></code></pre>

### Provide alternative ways to consume data

<p>If you have a figure that can’t be described by alt text, place the content in a different format.</p>

<example>
<figure>
  <img src="media/images/web/figure/pie-chart.png" alt="2020 sales by item" loading="lazy">
  <details>
    <summary>
      2020 sales
    </summary>
    <table id="sales-breakdown">
        <caption>
          Breakdown of 2020 sales percentages by item
        </caption>
        <thead>
          <tr>
            <th scope="column">
              Toilet paper
            </th>
            <th scope="column">
              Bread makers
            </th>
            <th scope="column">
              Moving boxes
            </th>
            <th scope="column">
              Exercise mats
            </th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>
              38%
            </td>
            <td>
              18%
            </td>
            <td>
              12%
            </td>
            <td>
              32%
            </td>
          </tr>
        </tbody>
      </table>
  </details>
</figure></example>

<pre><code class="hljs language-html" data-lang="html"><span class="hljs-tag">&lt;<span class="hljs-name">figure</span>&gt;</span>
  <span class="hljs-tag">&lt;<span class="hljs-name">img</span>
    <span class="hljs-attr">src=</span><span class="hljs-string">"/assets/images/examples/pie-chart.png"</span>
    <span class="hljs-attr">alt=</span><span class="hljs-string">"2020 sales by item"</span>&gt;</span></span></span>

  <span class="hljs-tag"">&lt;<span class="hljs-name">details</span>&gt;</span>
    <span class="hljs-tag"">&lt;<span class="hljs-name">summary</span>&gt;</span>
      2020 sales
    <span class="hljs-tag"">&lt;<span class="hljs-name">/summary</span>&gt;</span>

    <span class="hljs-tag"">&lt;<span class="hljs-name">table</span> <span class="hljs-attr">id=</span><span class="hljs-string">"sales-breakdown"</span>&gt;</span></span>
        <span class="hljs-tag"">&lt;<span class="hljs-name">caption</span>&gt;</span>
          Breakdown of 2020 sales percentages by item
        <span class="hljs-tag">&lt;<span class="hljs-name">/caption</span>&gt;</span>
        <span class="hljs-tag">&lt;<span class="hljs-name">thead</span>&gt;</span>
          <span class="hljs-tag">&lt;<span class="hljs-name">tr</span>&gt;</span>
            <span class="hljs-tag">&lt;<span class="hljs-name">th</span> <span class="hljs-attr">scope=</span><span class="hljs-string">"column"</span>&gt;</span>
              Toilet paper
            <span class="hljs-tag">&lt;<span class="hljs-name">/th</span>&gt;</span>
            <span class="hljs-tag"><span class="hljs-name">&lt;th</span></span> <span class="hljs-attr">scope=</span><span class="hljs-string">"column"</span>&gt;</span>
              Bread makers
            <span class="hljs-tag">&lt;<span class="hljs-name">/th</span>&gt;</span>
            <span class="hljs-tag">&lt;<span class="hljs-name">th</span> <span class="hljs-attr">scope=</span><span class="hljs-string">"column"</span>&gt;</span>
              Moving boxes
            <span class="hljs-tag">&lt;<span class="hljs-name">/th</span>&gt;</span>
            <span class="hljs-tag">&lt;<span class="hljs-name">th</span> <span class="hljs-attr">scope=</span><span class="hljs-string">"column"</span>&gt;</span>
              Exercise mats
            <span class="hljs-tag">&lt;<span class="hljs-name">/th</span>&gt;</span>
          <span class="hljs-tag">&lt;<span class="hljs-name">/tr</span>&gt;</span>
        <span class="hljs-tag">&lt;<span class="hljs-name">/thead</span>&gt;</span>
        <span class="hljs-tag">&lt;<span class="hljs-name">tbody</span>&gt;</span>
          <span class="hljs-tag">&lt;<span class="hljs-name">tr</span>&gt;</span>
            <span class="hljs-tag">&lt;<span class="hljs-name">td</span>&gt;</span>
              38%
            <span class="hljs-tag">&lt;<span class="hljs-name">/td</span>&gt;</span>
            <span class="hljs-tag">&lt;<span class="hljs-name">td</span>&gt;</span>
              18%
            <span class="hljs-tag">&lt;<span class="hljs-name">/td</span>&gt;</span>
            <span class="hljs-tag">&lt;<span class="hljs-name">td</span>&gt;</span>
              12%
            <span class="hljs-tag">&lt;<span class="hljs-name">/td</span>&gt;</span>
            <span class="hljs-tag">&lt;<span class="hljs-name">td</span>&gt;</span>
              32%
            <span class="hljs-tag">&lt;<span class="hljs-name">/td</span>&gt;</span>
          <span class="hljs-tag">&lt;<span class="hljs-name">/tr</span>&gt;</span></span>
        <span class="hljs-tag">&lt;<span class="hljs-name">/tbody</span>&gt;</span>
      <span class="hljs-tag">&lt;<span class="hljs-name">/table</span>&gt;</span>
  <span class="hljs-tag">&lt;<span class="hljs-name">/details</span>&gt;</span></span>
<span class="hljs-tag">&lt;<span class="hljs-name">/figure</span>&gt;</span></span></code></pre>

### Provide alternative interactions with dynamic figures

<p>When building maps, add a search or filtering feature for those who can’t use a mouse.</p>

<pre><code class="hljs language-html" data-lang="html"><span class="hljs-tag">&lt;<span class="hljs-name">map-embed</span>&gt;</span><span class="hljs-tag">&lt;<span class="hljs-name">/map-embed</span>&gt;</span></span class="hljs-tag">

<span class="hljs-tag">&lt;<span class="hljs-name">form</span> <span class="hljs-attr">role=</span><span class="hljs-string">"search"</span> 
      <span class="hljs-attr">aria-label=</span><span class="hljs-string">"Location search"</span>&gt;</span>
  <span class="hljs-tag">&lt;<span class="hljs-name">label</span><span class="hljs-attr"> for=</span><span class="hljs-string">"search"</span><span class="hljs-tag">&gt;</span></span>
  Search for a location
  <span class="hljs-tag">&lt;<span class="hljs-name">/label</span>&gt;</span>
  <span class="hljs-tag">&lt;<span class="hljs-name">input</span> <span class="hljs-attr">type=</span><span class="hljs-string">"search"</span> <span class="hljs-attr">id=</span><span class="hljs-string">"search"</span>&gt;</span>
  <span class="hljs-tag">&lt;<span class="hljs-name">button</span><span class="hljs-attr"> type=</span><span class="hljs-string">"submit"</span>&gt;</span>
    Search
  <span class="hljs-tag">&lt;<span class="hljs-name">/button</span>&gt;</span>
<span class="hljs-tag">&lt;<span class="hljs-name">/form</span>&gt;</span></code></pre>

## Developer Notes

### Name
<ul>
  <li>Use <code>alt="Descriptive figure content"</code> for images</li>
  <li>Supply a heading for interactive figures or <code>aria-label="Figure name"</code> can be used as well</li>
</ul>

### Role
<ul>
  <li>Wrap charts and tables in a <code>&lt;figure&gt;</code> element where applicable</li>
  <li>Include <code>&lt;figcaption&gt;</code> to describe the figure</li>
  <li>Use <code>&lt;cite&gt;</code> to label sources</li>
</ul>

### Group
<ul>
  <li>Provide alternative ways to consume content
    <ul>
      <li>Examples:
        <ul>
          <li>A map of phone coverage areas includes a search function</li>
          <li>A chart embedded as an image includes a table of the data</li>
          <li>A graphic showing phone plan benefits is followed by an unordered list of the benefits below a plan name heading.</li>
        </ul>
      </li>
    </ul>
  </li>
</ul>
